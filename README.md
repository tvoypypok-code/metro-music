# Metro Music

**A Windows Phone 8.1 "Xbox Music"-style music player for Android.**
Panorama home, pivots, artist photos behind your music, a live tile with the artist's name
crawling across it — the way the music app on a Lumia looked and felt, rebuilt for modern Android.

> Unofficial fan project, not affiliated with or endorsed by Microsoft. Xbox Music's servers are
> long gone, so all online data comes from free public sources.

<p>
  <img src="screenshots/01-now-playing.png" width="24%">
  <img src="screenshots/03-collection.png" width="24%">
  <img src="screenshots/05-artist.png" width="24%">
  <img src="screenshots/06-album-review.png" width="24%">
</p>
<p>
  <img src="screenshots/08-live-tile.png" width="49%">
  <img src="screenshots/07-volume-band.png" width="49%">
</p>

## Download

**[⬇ Latest APK (Releases)](../../releases/latest)** — requires **Android 13 or newer**, about 0.5 MB.

### How to install
1. Open the Releases link above on your phone and download `MetroMusic-x.y.apk`.
2. Open the downloaded file. Android will ask to allow installs from your browser or file
   manager — allow it for this one install.
3. Open **Music**, allow access to music and audio, and your collection appears.

Updates install over the old version; your playlists and settings stay.

## Features

- **Panorama home** — now playing, recent, collection; the big title and the artist photo move
  with parallax as you swipe
- **Pivots** — artists, albums, songs, genres, playlists; artist pages (albums with years,
  songs, biography), album pages (songs and a review)
- **Artist photos** in the background (full colour, dimmed), Wikipedia biographies and album
  descriptions — MusicBrainz, TheAudioDB, Deezer, Wikipedia, iTunes
- **Live tile** widget — the artist photo with the full name scrolling in two rows
- Turnstile and feather animations, app bar with the "…" menu, jump-list letters, tilt on tap
- **Flick the cover** up for the next song, down for the previous one
- **"showing: all music"** filter — all music / on my phone / streaming
- **Select** mode — tick several songs, then play, add to a playlist, download or delete them
- **OneDrive "Music" folder** — sign in, stream your cloud music, download songs or albums for
  offline listening
- **Windows Phone volume band** when you press the volume keys in the app
- Playlists, play queue, search, shuffle/repeat, media notification and lock-screen controls
- English, Ukrainian, Russian, Simplified Chinese (中文) and Japanese (日本語); rename the big "music"
  title; use your own font (TTF/OTF)
- Small, plain Java, no ads, no trackers

## Testing — what to look at

Please try it with your own music and open an **[Issue](../../issues)** for anything that
crashes, looks wrong or differs from the original Windows Phone app. Helpful to include:
your phone model and Android version, what you did, and a screenshot.

Known limits:
- Android 13+ only.
- OneDrive works with **personal** Microsoft accounts (not work or school accounts).
  If signing in in the browser fails, use **sign in with a code** in settings and enter the code
  at microsoft.com/link on any device.
- No streaming services (Spotify etc.) — it plays your own files and your OneDrive Music folder.

## Credits

- Font: [Open Sans](https://github.com/googlefonts/opensans), SIL Open Font License 1.1.
- Online data: MusicBrainz, TheAudioDB, Deezer, Wikipedia, iTunes Search.
- Inspired by Xbox Music for Windows Phone 8.1 by Microsoft.

---

## По-русски

**Metro Music** — музыкальный плеер для Android в стиле «Музыки» (Xbox Music) из Windows Phone 8.1:
панорама, вкладки-пивоты, фото исполнителя за музыкой, живая плитка с бегущим именем исполнителя.
Неофициальный фанатский проект, не связан с Microsoft.

**Скачать:** раздел **[Releases](../../releases/latest)**, файл `MetroMusic-x.y.apk`.
Нужен **Android 13 или новее**.

**Установка:** скачайте APK на телефон, откройте файл, разрешите установку из браузера или
файлового менеджера, затем откройте «Музыка» и дайте доступ к музыке. Обновления ставятся поверх,
плей-листы и настройки сохраняются.

**Что умеет:** панорама и пивоты как на Lumia, фото и биографии исполнителей, описания альбомов,
живая плитка, свайп обложки вверх/вниз для смены песни, фильтр «показано: вся музыка», режим
выбора нескольких песен, папка Music из OneDrive (слушать из облака и скачивать), панель громкости
как на Windows Phone, плей-листы, очередь, поиск, свой заголовок и свой шрифт, языки: русский,
украинский, английский, китайский (упрощённый), японский.

**Нашли ошибку?** Создайте **[Issue](../../issues)**: модель телефона, версия Android, что делали,
скриншот. OneDrive работает с личными аккаунтами Microsoft; если вход через браузер не проходит,
используйте «войти по коду» в настройках.
