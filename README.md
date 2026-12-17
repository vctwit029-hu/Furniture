# Maison Aurel — Furniture & Objects

A premium, responsive furniture storefront concept for Maison Aurel.

## Project structure

- `index.html` — complete static storefront, styles and client-side interactions.
- No build step or package installation is required. The site can be deployed directly to Vercel as a static site.

## Included experience

- Editorial hero and image-led luxury furniture direction
- Responsive navigation and mobile menu
- Product collection with category filters and sorting
- Product detail quick view
- Wishlist interaction
- Shopping bag with quantity controls
- Interior mood selector / showroom gallery
- Materials and brand-story sections
- Enquiry and availability-request flows using the visitor's email application

## Before public launch

This is currently a brand/demo storefront. Replace the sample product catalogue and remote editorial images with approved brand photography and real product information. Configure `CONFIG.enquiryEmail` in `index.html` with the business's real inbox. Product prices are intentionally shown as "Price on request" because no approved price list was supplied.

The enquiry and bag buttons currently use `mailto:`. No payment provider, inventory service, customer database, order management, or server-side form endpoint is connected. Do not represent the current flow as a completed online checkout.

## Deployment

The repository is connected to Vercel. Pushes to `main` can trigger production deployments once the Vercel Git integration is active.


## Showroom film asset

Upload the supplied MP4 to the repository root with this exact filename: `maison-aurel-showroom.mp4`. The homepage scroll-scrubs `/maison-aurel-showroom.mp4` through the pinned showroom tour section. Keep the file as an MP4 and do not rename it.
