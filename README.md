# Flow State

Flow State helps MIT students find places to study on campus. Explore study spots using an interactive map, filter by amenities like Wi-Fi and outlets, and read reviews to find a spot that works for you.

[Try Flow State](https://megna10-rojinaadhikarii-6.onrender.com/)

## Features

- Browse campus study spots on a map or in the discovery feed.
- Search for spots and filter by amenities or study preferences.
- Sign in with Google to bookmark spots, write reviews, and add new locations.
- Use the Study Corner to manage tasks and run a focus timer.

## Built with

React, Vite, React Leaflet, Node.js, Express, MongoDB, Mongoose, and Google OAuth.

## Run locally

1. Clone the repository and run `npm install`.
2. Create a `.env` file in the root with `MONGO_SRV` and `SESSION_SECRET`.
3. To use Google sign-in, configure the same OAuth client ID in the frontend and in `server/auth.js`.
4. Run `npm start` for the API and `npm run dev` for the frontend in separate terminals.
5. Open [localhost:5173](http://localhost:5173).

Built as a team project for MIT web.lab Programming Competition. Earned semifinalist recognition.
