# Umair Ali — Photography Portfolio

A cinematic photography portfolio built with Next.js, React, TypeScript, and Tailwind CSS. The site presents Umair Ali's photography, visual stories, editing workflow, free Lightroom presets, and contact information.

## Features

- Responsive photography portfolio with animated hero and scroll-based transitions
- Home page with featured work, photography statistics, presets, and blog highlights
- Gallery page backed by a Pexels collection, with local-image fallback support
- About page with interactive photography stories, carousels, drag interactions, and equipment information
- MDX-powered blog with statically generated post pages
- Free Lightroom XMP preset downloads
- Contact form powered by a server action and Resend
- Optimized images using `next/image`
- Reduced-motion support for users who prefer less animation
- Vercel Speed Insights integration

## Requirements

- Node.js 20 or newer
- npm

## Getting started

Install dependencies:

```bash
npm install
```

Create a local environment file:

```bash
cp .env.example .env.local
```

On Windows PowerShell, you can copy the file with:

```powershell
Copy-Item .env.example .env.local
```

Add the required values described below, then start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Environment variables

Create `.env.local` in the project root. Do not commit this file or expose secret values in client-side code.

| Variable | Required | Description |
| --- | --- | --- |
| `PEXELS_API_KEY` | No | API key used to load photos from Pexels. If omitted, the site uses the local gallery defined in `lib/photos.ts`. |
| `PEXELS_COLLECTION_ID` | No | Pexels collection ID requested by the gallery and home page. Required together with `PEXELS_API_KEY` for remote gallery photos. |
| `RESEND_API_KEY` | For contact email | API key used by the contact form to send email through Resend. |
| `CONTACT_TO_EMAIL` | For contact email | Destination email address for messages submitted through the contact form. |

Example:

```env
PEXELS_API_KEY=your_pexels_api_key
PEXELS_COLLECTION_ID=your_collection_id
RESEND_API_KEY=re_your_resend_api_key
CONTACT_TO_EMAIL=you@example.com
```

If either Pexels variable is missing, `lib/pexels.ts` safely falls back to the local photos. If either Resend variable is missing, the contact form displays a configuration message instead of attempting to send email.

## Available scripts

```bash
npm run dev      # Start the development server
npm run lint     # Run ESLint
npm run build    # Create a production build
npm run start    # Start the production server
```

## Project structure

```text
app/                    Next.js routes and server actions
  about/                Interactive photography story page
  api/download/[id]/    Preset download endpoint
  blog/                 Blog listing and individual posts
  contact/              Contact page and email server action
  gallery/              Photography gallery
  presets/              Preset listing page
components/             Shared UI and interactive components
content/blog/           MDX blog posts
content/presets/        Lightroom XMP preset files
lib/                    Photo, blog, preset, and story data helpers
public/images/           Local portfolio and preset preview images
```

## Adding content

### Blog posts

Add an `.mdx` file to `content/blog/` with frontmatter matching this format:

```md
---
title: "Post title"
date: "2026-11-27"
excerpt: "A short description shown in the post list."
tag: "Editing"
---

Post content goes here.
```

The post slug is generated from the filename. For example, `my-new-post.mdx` becomes `/blog/my-new-post`.

### Lightroom presets

1. Add the `.xmp` file to `content/presets/`.
2. Add its metadata and preview image to `lib/presets.ts`.
3. Put the preview image in `public/images/presets/`.

The download endpoint only serves files referenced by the preset list, rather than accepting arbitrary filesystem paths.

### Local gallery photos

Update `lib/photos.ts` and add the referenced images under `public/images/gallery/`. Local photos are used automatically when the Pexels integration is not configured or unavailable.

## Deployment

The project can be deployed to a Next.js-compatible host such as Vercel:

1. Import the repository into the hosting provider.
2. Add the environment variables from the table above in the project settings.
3. Use `npm run build` as the build command.
4. Use `npm run start` as the production start command when required by the host.

The Pexels collection and Resend variables are optional, but the corresponding integrations will not work without them.

## Notes

- Keep API keys and email credentials in environment variables only.
- The contact form includes a honeypot field, but production deployments should also consider rate limiting.
- Remote Pexels images are restricted in `next.config.ts` to the `images.pexels.com` hostname.
