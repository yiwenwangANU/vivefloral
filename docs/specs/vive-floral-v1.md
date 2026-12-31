# Vive Floral online shop: v1 spec

Status: draft for review
Date: 2026-12-30
Design: https://claude.ai/artifact/RWcoM7Mo2bKv9U9SXkXhQ3 (private to its owner)

Decision references such as (Q5) point to the numbered questions in the planning interview. Gaps the interview did not cover were settled afterwards and are listed under [Confirmed assumptions](#confirmed-assumptions).

## Problem Statement

Vive Floral is a florist at 401 King St, Newtown NSW. It has a finished visual design for an online shop but no working site. Customers cannot browse, choose a delivery date or pay online, and staff have nowhere to manage products and web orders.

The design covers appearance at desktop width. It does not define delivery rules, pricing behaviour, order handling, error states or mobile layouts.

## Solution

A real, public shop where a customer can go from browsing to a paid, scheduled delivery without an account, plus an admin that non-technical staff can use to run it.

- The coloured "Design" row of the canvas is the visual source of truth. Anything found only in the grey "Wireframe" row is out of v1 (Q2).
- There is no fixed launch date. The shop opens quietly when ready, and Valentine's week should not be its first real test (Q12).

## Launch blockers

The build can proceed without these, using clearly marked sample data. The shop cannot open without them.

| Needed | Used for |
| --- | --- |
| Access to the domain's DNS settings | Public site, sending email |
| ABN and confirmation of GST registration | Tax invoice |
| Prices, sizes and product facts | Catalogue |
| Add-on names, prices (soft toys, chocolates, balloons) | Product page |
| Photo source, usage rights, and photos of real arrangements | Whole site |
| Reviewed policy text | Policies page |
| One-line store description | Home footer |
| Owner-controlled Stripe, Vercel, Neon and Resend accounts | Production |

### Supplied details

- **Shop email:** viveflorist@gmail.com. It receives order alerts and contact form messages, and is shown on the contact page.
- **Domain:** www.vivefloral.com.au. The address without "www" redirects to it.
- **Sending email:** the site sends from an address on vivefloral.com.au, because Resend cannot send from a Gmail address. Replies to customer emails go to the shop email.
- **Delivery areas and fees:** see [Delivery areas and fees](./delivery-areas.md).

## User Stories

### Browsing

1. As a customer, I want to see best sellers on the home page, so that I can choose quickly.
2. As a customer, I want to shop by occasion, so that I can find something suitable.
3. As a customer, I want to filter by colour, occasion, product type and price, so that I can narrow the range.
4. As a customer, I want to combine filters and clear them all at once, so that I can explore freely.
5. As a customer, I want filters kept in the page address, so that I can share a view or use the back button.
6. As a customer, I want to search from any page, so that I can find a flower by name.
7. As a customer, I want a clear message when nothing matches, so that I know to change my filters.
8. As a customer, I want to see which products are sold out, so that I don't try to order them.
9. As a phone user, I want a menu, grid and checkout made for a small screen, so that I can order comfortably.
10. As a keyboard or screen-reader user, I want every control to be reachable and labelled, so that I can order independently.

### Choosing a product

11. As a customer, I want to choose a size where one is offered, so that I can match my budget.
12. As a customer, I want to add soft toys, chocolates or balloons, so that I can make a fuller gift.
13. As a customer, I want to write a gift message, so that the recipient knows who sent the flowers.
14. As a customer, I want to add a product from its card without leaving the page, so that I can keep browsing.
15. As a customer, I want "Buy it now" to take me straight to checkout with my whole cart, so that nothing is left behind.
16. As a customer, I want to see related products, so that I can compare alternatives.

### Cart and checkout

17. As a customer, I want to change quantities or remove items, so that I can correct my order.
18. As a customer, I want to see and edit each gift message in the cart, so that I can fix mistakes before paying.
19. As a customer, I want to check out as a guest, so that I don't need an account.
20. As a customer, I want to see the delivery fee for my suburb, or be told if it isn't covered, so that I don't pay for an impossible delivery.
21. As a customer, I want to pick only dates that are really available, so that I can trust the delivery date.
22. As a customer, I want to add delivery instructions, so that the driver knows what to do.
23. As a customer, I want to enter a promo code and see the discount, so that I know it worked.
24. As a customer, I want to pay by card or Afterpay, so that I can use the method I prefer.
25. As a customer, I want to enter a different billing address, so that I can send gifts elsewhere.
26. As a customer, I want errors shown beside the field concerned, so that I can fix them quickly.
27. As a customer, I want a failed payment to keep my cart and details, so that I can try again.

### After ordering

28. As a customer, I want a confirmation page and email, so that I know the order went through.
29. As a customer, I want the email to work as a tax invoice, so that I have a record.
30. As a customer, I want an email when my flowers are on their way, so that I know when to expect them.
31. As a customer, I want clear policies and a contact form, so that I can get help or request a change.

### Running the shop

32. As staff, I want an email and an admin entry for each paid order, so that none are missed.
33. As staff, I want to see each order's items, sizes, add-ons, gift messages, date and address, so that I can prepare it.
34. As staff, I want to mark an order out for delivery, so that the customer is told automatically.
35. As staff, I want to mark a product or add-on sold out, so that customers can't order it.
36. As the owner, I want to edit products, photos, prices and occasions, so that the shop stays current.
37. As the owner, I want to choose and order the best sellers, so that I control what is promoted.
38. As the owner, I want to edit the delivery suburbs, their fees and the cut-off, so that no developer is needed.
39. As the owner, I want to block delivery dates, so that I can close for holidays or stop orders when full.
40. As the owner, I want to create simple promo codes, so that I can run offers.
41. As the owner, I want to refund an order, so that I can resolve problems.
42. As the owner, I want staff logins with limited access, so that prices and settings are protected.

## Implementation Decisions

### Platform (Q13, Q24, Q25)

- The existing Next.js app hosts both the storefront and a Payload CMS admin.
- Production uses Vercel (a paid plan, as this is commercial), Neon Postgres in Sydney, Vercel Blob for photos and Resend for email. The business owns every account.
- Payload 3.97.0 declares support for the installed Next.js 16.5.3 and React 19.3.1.
- Payload requires Node 22.23.5 or later on the 22 line. The development machine has 22.22.1 and must be upgraded.
- Cache Components is currently enabled. **The first task is a compatibility test of the Payload admin with it on.** If the admin does not work cleanly, the setting is turned off.

### Design (Q2, Q3, Q4, Q33)

- The palette becomes shared design tokens: plum, sage, blush, peach and neutral.
- Fonts are Philosopher (logo and page titles), Bricolage Grotesque (section headings) and Figtree (everything else).
- Mobile layouts are new work: hamburger menu, two-column product grid and stacked checkout.
- Policies is one page with five sections (delivery, substitutions, returns, privacy, terms), styled like Contact. Footer links jump to the matching section.
- Copy uses Australian spelling, including "Colour". The customer-facing name is always "Vive Floral".

### Catalogue (Q8, Q9, Q11, Q18, Q29)

- A product has a name, description, photos with alt text, one or more types, colours, occasions, and one or more priced sizes.
- Sizes are optional. A product without a size choice has a single price.
- Product cards and price filters use the product's lowest price.
- Within one filter group, any match counts. Across groups, all must match. Price allows one choice.
- Filter and search state lives in the URL. Occasions and Plants in the nav are links to filtered views of Flowers.
- Availability is an on/off switch per product and add-on. All sizes of a product are available or sold out together. There are no stock counts. Sold-out products stay visible with the button disabled.
- Best sellers are chosen and ordered in the admin.
- "You may also like" shows up to four available products sharing a type or occasion.

### Cart (Q6, Q7, Q8, Q9, Q28)

- A cart line is a product, size, set of add-ons, gift message and quantity.
- Add-ons multiply with quantity: two bouquets with chocolates means two boxes.
- There is one gift message per cart line, up to 200 characters, editable in the cart and repeated on the confirmation.
- "Add to cart" on a card adds one Standard size without add-ons, keeps the customer on the page and shows a short confirmation.
- "Buy it now" adds the configured product and opens checkout with the whole cart.

### Delivery (Q5, Q6, Q16, Q17)

- Each order has one recipient, one address and one delivery date.
- Delivery is limited to listed suburbs, with the state fixed to NSW. There is no pickup.
- Each suburb has its own fee, listed in [Delivery areas and fees](./delivery-areas.md). This replaces the flat fee agreed in the interview. There is no free-delivery threshold.
- A postcode alone does not decide coverage or the fee, because suburbs sharing a postcode can differ. The customer enters a postcode and picks a suburb from those listed for it.
- Suburbs without a quoted fee cannot be ordered online. The customer is told this and pointed to the contact page.
- Same-day orders close at 1pm Sydney time, including during daylight saving. Delivery runs seven days a week, up to 60 days ahead, except blocked dates.
- There are no time slots.
- The suburbs and their fees, the cut-off and blocked dates are admin settings.
- The server rechecks every delivery rule when payment is attempted, as a checkout page may have been open past the cut-off.

### Pricing, promo codes and tax (Q19, Q27)

- All prices are in Australian dollars and include GST.
- The server calculates every total. Prices sent by the browser are never trusted.
- A promo code takes a percentage or fixed amount off, with optional expiry and minimum spend. One code per order. It never discounts delivery.
- The confirmation email doubles as a tax invoice with the ABN and GST amount. The owner should confirm its wording with an accountant.

### Payment (Q14, Q30)

- Stripe handles cards and Afterpay. Card fields are Stripe's hosted fields styled to match, so card numbers never reach the shop's server.
- PayPal is hidden from checkout and the footer. Stripe does not offer PayPal to Australian businesses, so adding it later means a separate integration.
- An order is confirmed by Stripe's server notification, not by the customer reaching the confirmation page. Repeated notifications must not create duplicate orders or emails.

### Orders and email (Q10, Q20, Q21, Q22)

- Checkout is guest only.
- A paid order emails the customer and the shop, and appears in the admin.
- Marking an order out for delivery emails the customer. There is no SMS.
- Customers cannot change or cancel orders themselves. Staff handle requests, with a suggested policy deadline of the cut-off on the day before delivery.
- An order keeps its own copy of names, prices and options, so later product edits don't alter past orders.
- The contact form emails the shop with the customer as reply-to, has basic spam protection, and promises a reply within one business day.

### Admin roles (Q31)

| | Owner | Staff |
| --- | --- | --- |
| View and update orders | Yes | Yes |
| Change availability | Yes | Yes |
| Edit products and prices | Yes | No |
| Promo codes and settings | Yes | No |
| Manage users | Yes | No |

### Analytics (Q32)

- Privacy-friendly page analytics only. No advertising pixels.

### Build stages (Q34)

Each stage ends with a review.

1. **Foundation:** Payload compatibility test, design tokens and fonts, nav and footer, product data.
2. **Browsing:** Home, Flowers, product page, search, Contact and Policies.
3. **Buying:** cart, delivery rules, promo codes, Stripe checkout, confirmation and emails.
4. **Running the shop:** order statuses, refunds, staff roles and blocked dates.
5. **Launch:** real content, full test orders, accessibility and mobile checks, domain.

## Testing Decisions

Tests check what a customer or staff member can observe, not internal structure. There are no existing tests to follow, though Vitest and Playwright are already installed.

Two test seams are proposed:

1. **The running site, through Playwright.** This is the main seam. It covers browsing and filtering, cart changes, the purchase path using Stripe's test mode, rejected suburbs, failed payments and staff permissions, on desktop and mobile sizes.
2. **The order rules, through Vitest.** Given a cart, settings, promo code and current time, the rules return totals or reasons for rejection. This covers cases that are slow or awkward in a browser: suburb fees, the 1pm boundary, daylight saving, blocked dates, the 60-day limit, add-on multiplication, promo limits and GST.

## Out of Scope

- PayPal
- Wine or any other alcohol
- Pickup, time slots, and delivery outside the listed suburbs
- Several recipients in one order
- Customer accounts, self-service changes and order tracking pages
- Stock counting
- SMS
- Newsletter, marketing email and advertising pixels
- Wireframe-only elements: announcement bar, "How it works", Premium size, photo thumbnails and product info accordions
- Languages other than English

## Confirmed assumptions

These fill small gaps that the interview did not cover. Confirmed on 2026-12-31.

1. Refunds and order checks happen in the admin panel, not on the customer-facing site. Refunds are for the full amount and are owner-only.
2. The cart is stored on the customer's device and is not shared between devices.
3. All sizes of a product are available or sold out at the same time, so sizes have no switch of their own.
4. The site does not handle prices changing or items selling out while in a cart. Prices are updated during maintenance, and staff call the customer if an ordered item turns out to be sold out.
5. "Gift add-ons" in the home footer is removed, because add-ons are sold only with a product and have no page of their own.

## Further Notes

- **Wine:** NSW has a licence exemption for alcohol in genuine flower gifts, with conditions. How it interacts with same-day alcohol delivery rules was not confirmed. Check with Liquor & Gaming NSW before adding it. Stripe also lists alcohol as prohibited for Afterpay.
- **Afterpay:** Stripe may review the account's eligibility after activation, so enable it well before launch.
- **Legal text:** drafted policies need the owner's review, and ideally a professional's, before launch.

### Sources

- [Stripe: PayPal](https://docs.stripe.com/payments/paypal)
- [Stripe: Afterpay](https://docs.stripe.com/payments/afterpay-clearpay)
- [NSW: when a liquor licence isn't required](https://www.nsw.gov.au/business-and-economy/liquor-and-gaming/liquor-licensing/apply-manage/not-required)
- [Liquor & Gaming NSW: alcohol delivery laws](https://www.liquorandgaming.nsw.gov.au/resources/alcohol-delivery-laws)
- [Payload issue 14487: Cache Components](https://github.com/payloadcms/payload/issues/14487)
