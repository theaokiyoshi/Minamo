# Minamo

Minamo is an anime tracker for Android and the web by **Aoki Yoshi**. Find a show, see when it airs in your time zone, and keep track of the episodes you've watched. Your Library and notes stay on your device. No account or ads.

## Use Minamo

- **Web** — [Open Minamo in your browser](https://theaokiyoshi.github.io/Minamo/).
- **Android** — [Download the signed APK from GitHub Releases](https://github.com/theaokiyoshi/Minamo/releases) and open it on a device running Android 7.0 or later.

## Updating the Android app to V1.1

If Android accepts the update in place, open V1.1 to migrate your V1.0.2 Library, watched episodes, notes, font, and title language.

If Android reports a signing conflict or asks you to uninstall, **export a backup before removing the old app**. In V1.0.2, open Settings and choose **Export backup**. Confirm that the JSON file is in Downloads and contains your saved entries. Then uninstall the old copy, install V1.1, and choose **Settings → Data → Import**. V1.1 accepts V1.0.2 backups.

## Features

- **Discover** has a swipeable featured carousel and rows for the current season, popular anime, new releases, and upcoming shows.
- **Schedule** groups each day's episodes by local airtime, with a 12- or 24-hour clock.
- **Search** supports genres, tags, formats, status, season, year, score, episode count, and country.
- **Library** has five watch statuses, episode progress, personal notes, and several ways to sort your list.
- **Anime pages** bring together the synopsis, episode details, next scheduled airing, characters, staff, recommendations, and external viewing links where available.
- **Appearance** includes Dark and OLED themes, custom accent colours, four bundled fonts, and English, Romaji, or Native titles.

## Android project

The Android app uses Kotlin and a WebView. Its interface is in `app/src/main/assets/index.html`, alongside the four font files. Open the project in Android Studio and run the `app` module to try it locally.

## Credits

AniList provides the catalogue, ratings, and airing schedules. Jikan supplies additional MyAnimeList information for episodes and streaming links. Minamo is an independent project. [AniList](https://anilist.co) · [Jikan](https://jikan.moe) · [MyAnimeList](https://myanimelist.net)
