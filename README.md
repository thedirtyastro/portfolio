# Sarukhan Muthuraman Portfolio

A personal portfolio with a home page, an about page, a project list with a page for each project, and a contact form.

## Features

- GSAP animations and Lenis smooth scrolling
- Light and dark themes
- A resume viewer
- A contact form that sends email through Resend, limited to 5 messages an hour per visitor
- Sitemap and robots.txt

## Tech stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, GSAP, Lenis, Resend and Zod.

## Run it

```bash
git clone https://github.com/thedirtyastro/portfolio.git
cd portfolio
npm install
npm run dev        # http://localhost:3000
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm start` | Serves the production build |
| `npm run lint` | Checks the code with ESLint |

To use the contact form, add these to `.env.local`:

| Variable | Used for |
| --- | --- |
| `RESEND_API_KEY` | Sending email |
| `CONTACT_EMAIL` | Address that receives the messages |

## Editing content

- **Projects:** `app/data/projects.ts`
- **About page:** `app/components/about/`
- **Home page:** `app/components/home/`

## Project structure

```
app/              Pages, contact API route and global styles
app/components/   Page sections, header, footer and theme controls
app/data/         Project details
app/assets/       Images used on the pages
lib/              Email, form validation and rate limiting
```
