# Enterprise Shop 🛒

[![CI](https://github.com/tahadeab/enterprise-shop/actions/workflows/ci.yml/badge.svg)](https://github.com/tahadeab/enterprise-shop/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/tahadeab/enterprise-shop?style=flat&logo=github)](https://github.com/tahadeab/enterprise-shop/releases/latest)
[![CodeQL](https://github.com/tahadeab/enterprise-shop/actions/workflows/codeql.yml/badge.svg)](https://github.com/tahadeab/enterprise-shop/actions/workflows/codeql.yml)

[![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)](https://supabase.com)
[![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat&logo=stripe&logoColor=white)](https://stripe.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A **multi-vendor e-commerce platform** with three roles — **Buyer**, **Seller** and **Admin** — built on React + TypeScript + Vite, with Supabase (PostgreSQL, Auth, Storage, Edge Functions) and Stripe Checkout.

---

## ✨ Features

### Buyer experience
- 🏠 Storefront home, product catalog with search & filters, product details
- 🛒 Cart and wishlist
- 💳 Checkout with **Stripe Checkout** and payment verification
- 📦 Order history and account management

### Seller dashboard
- 🏪 Seller dashboard to manage products, stock and orders
- 📊 Sales overview

### Admin dashboard
- 🛡️ Platform administration: users, roles, products and orders

### Platform
- 🔐 Authentication: email/password + Google SSO (Supabase Auth)
- 👥 Role-based access control (Buyer / Seller / Admin) with route guards
- 🗄️ PostgreSQL schema with **Row Level Security (RLS)** on every table
- 🖼️ Product images in Supabase Storage
- ⚡ Supabase Edge Functions for Stripe: `create_stripe_checkout` and `verify_stripe_payment`
- 📱 Responsive UI with shadcn/ui + Tailwind CSS

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 · TypeScript · Vite |
| UI | Tailwind CSS · shadcn/ui (Radix UI) · Lucide icons |
| Routing | React Router v6 |
| State | React Context (`AuthContext`, `CartContext`) |
| Backend | Supabase — PostgreSQL, Auth, Storage, Edge Functions (Deno) |
| Payments | Stripe Checkout + webhook-free verification function |
| Linting | Biome · tsgo |

---

## 🗄️ Database Schema

Supabase migration: `supabase/migrations/01_create_initial_schema.sql`

| Table | Purpose |
|---|---|
| `profiles` | User profiles and role management |
| `categories` | Product categories |
| `products` | Product catalog |
| `orders` | Customer orders |
| `order_items` | Line items per order |
| `reviews` | Product reviews |
| `addresses` | Shipping addresses |
| `wishlists` | Saved products |

All tables are protected with Row Level Security policies.

---

## 📁 Project Structure

```
├── src/
│   ├── pages/            # Home, Products, ProductDetail, Cart, Checkout,
│   │                     # Orders, Wishlist, Account, SellerDashboard,
│   │                     # AdminDashboard, Login, PaymentSuccess, ...
│   ├── components/       # auth, product, common, ui/*
│   ├── contexts/         # AuthContext, CartContext
│   └── db/               # supabase client & data API
├── supabase/
│   ├── migrations/       # 01_create_initial_schema.sql
│   └── functions/        # create_stripe_checkout, verify_stripe_payment
├── docs/
├── SETUP.md              # detailed setup guide
├── STRIPE_SETUP.md       # Stripe configuration
└── PROJECT_SUMMARY.md    # architecture overview
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and pnpm
- A Supabase project
- A Stripe account

### 1) Clone & install

```bash
git clone https://github.com/tahadeab/enterprise-shop.git
cd enterprise-shop
pnpm install
```

### 2) Environment variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

### 3) Database

Run `supabase/migrations/01_create_initial_schema.sql` in the Supabase SQL editor (or with the Supabase CLI):

```bash
supabase db push
```

### 4) Edge Functions & Stripe

Deploy the two functions and set their secrets:

```bash
supabase functions deploy create_stripe_checkout
supabase functions deploy verify_stripe_payment
supabase secrets set STRIPE_SECRET_KEY=sk_...
```

See [STRIPE_SETUP.md](STRIPE_SETUP.md) and [SETUP.md](SETUP.md) for the full walkthrough.

### 5) Run

```bash
pnpm dev      # http://localhost:5173
pnpm build    # production build
pnpm lint
```

---

## 🔒 Security

- Row Level Security enabled on all tables
- Role-based route guards (`RequireAuth`) for Buyer / Seller / Admin areas
- Service-role and Stripe secret keys only inside Edge Functions
- Anonymous Supabase key only in the frontend

---

## 📄 License

MIT — see [LICENSE](LICENSE).

**Author:** Taha Dhiab · [github.com/tahadeab-ai](https://github.com/tahadeab-ai)
