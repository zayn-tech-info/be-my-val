# Be My Val

A small interactive Valentine page that asks one question and makes saying no difficult: the No button moves away, and accepting triggers a confetti celebration.

Live demo: https://be-my-val-zayn.vercel.app

## Features

- Playful moving No button
- Confetti celebration on acceptance
- Simple, focused single-page experience

## Tech stack

- React, TypeScript, Vite (in `client/`)

## How it works

The client renders the question and tracks pointer interaction with the No button, repositioning it as the user tries to click. Clicking Yes switches the page to its celebration state.

## Getting started

```bash
cd client
npm install
npm run dev
```
