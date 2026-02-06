# Pet Sitting Marketplace — Project Plan

## Vision

Build a trusted, lifestyle‑driven pet sitting marketplace for surf towns and coastal communities.

Pet owners post their homes and pets for free.
Pet sitters pay a yearly subscription to apply for sits in desirable locations.

This is not a gig marketplace.
It is about trust, belonging, and lifestyle alignment.

Think:
TrustedHousesitters × Rover × surf culture.

---

## Team

- Founder / Product / Taste: You
- Product, UX, Architecture, Implementation: Me

Two people. Ruthless focus.

---

## Core Marketplace Model

### Roles

#### Pet Owners (Supply)
- Free
- Post listings (home + pets + dates)
- Receive applications
- Choose who stays
- Leave reviews

#### Pet Sitters (Demand)
- Pay yearly subscription
- Browse listings
- Apply to sits
- Message owners
- Build reputation

---

## Value Proposition

### For Pet Owners
- Trusted sitters stay in your home and care for your pets
- Free to use
- Multiple applicants give choice and control
- Sitters aligned with coastal / surf lifestyle

### For Pet Sitters
- Access to desirable locations
- Housing and experience, not jobs
- Predictable yearly cost
- Identity upgrade: traveler, not gig worker

---

## Business Model

- Revenue: Yearly subscriptions (sitters only)
- No per‑booking fees
- No owner fees
- Two tiers max (MVP ships with one)

---

## Tech Stack

- Frontend: Next.js
- Auth: Firebase Auth
- Database: MongoDB (Atlas)
- Payments: Stripe (subscriptions)
- Email: Resend
- Hosting: Vercel

---

## MVP Scope

### 1. Authentication and Roles
- Firebase Auth
- Role selected during onboarding: `owner` or `sitter`
- Role is fixed unless changed by support

### 2. Listings (Owners)

Owners can:
- Create a listing for free
  - Location
  - Dates
  - Pets (type, count, notes)
  - Home description
  - Photos
- View applicants
- Accept or reject sitters
- Message accepted sitter
- Leave review after sit

### 3. Browsing and Applications (Sitters)

Sitters can browse:
- Locations
- Dates
- Pets
- Number of applicants

Subscription required to:
- Apply to listings
- Message owners
- Create public sitter profile
- Receive email notifications

### 4. Applications Flow

- Sitters apply with:
  - Short intro message
  - Availability confirmation
- Owners see applicant cards and sitter profiles
- Acceptance:
  - Opens messaging
  - Reveals contact info (email)

### 5. Messaging

- In‑platform messaging
- Email notifications via Resend
- Contact info revealed after acceptance

### 6. Reviews and Trust

- Reviews only after completed sit
- One review per sit
- Visible on profiles
- Simple, human language

---

## Data Model (High Level)

### Users
- id
- role (`owner` or `sitter`)
- name
- photo
- bio
- location
- verifiedFlags
- subscriptionStatus (sitters)

### Listings
- id
- ownerId
- location
- dates
- pets
- homeDescription
- images
- status

### Applications
- id
- listingId
- sitterId
- message
- status (`pending`, `accepted`, `rejected`)
- createdAt

### Reviews
- id
- reviewerId
- revieweeId
- listingId
- rating
- text

### Messages
- threadId
- senderId
- content
- createdAt

---

## UX and Design Principles

- Calm, coastal, human
- Real photography only
- No price‑driven UI
- Pets first, house second
- Faces everywhere
- Language emphasizes trust and lifestyle

Avoid:
- Gig terminology
- Book‑now CTAs
- SaaS dashboards

---

## Build Order

### Phase 1 — Foundation
- Repo setup
- Firebase Auth
- Role‑based routing
- MongoDB connection

### Phase 2 — Listings
- Owner create listing
- Browse listings
- Listing detail page

### Phase 3 — Applications
- Apply flow
- Applicant management
- Acceptance logic

### Phase 4 — Payments
- Stripe yearly subscription
- Gate apply and messaging
- Subscription state sync

### Phase 5 — Messaging and Email
- In‑app messaging
- Resend notifications
- Contact reveal on acceptance

### Phase 6 — Reviews
- Post‑sit review flow
- Profile reputation

---

## Success Criteria

- Owners can post listings with ease
- Sitters clearly understand why they should pay
- Applications feel intentional, not spammy
- Trust is visible everywhere
- Marketplace can run manually without breaking

---

## Explicit Non‑Goals

- Insurance automation
- Mobile apps
- AI matching
- Dynamic pricing
- Social feeds
- Internationalization

---

## Product North Star

If this feels like:
"People I would trust with my home and my pets"

We are doing it right.
