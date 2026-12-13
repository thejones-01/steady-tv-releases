# Installing Steady TV

Works on Google TV / Android TV boxes (onn, Chromecast with Google TV, Shield…) and on
**Fire TV Sticks running Fire OS**. It does not work on the newest Fire TV models that run
Amazon's **Vega OS**. To check a Fire TV: Settings › My Fire TV › About. If it says Fire OS, you're fine.

You need: the TV on the internet, the remote, about 10 minutes, and your own portal address and
MAC address (from your TV provider).

---

## 1. Install the free "Downloader" app

- **Fire TV:** Home › Find (magnifier) › search **Downloader** › the orange icon by AFTVnews › Get.
- **Google TV:** Apps › Search for apps › **Downloader** by AFTVnews › Install.
  Several look-alikes show up; pick the one whose developer is **AFTVnews** (orange icon).

## 2. Allow Downloader to install apps (one time)

Easiest: skip this for now. In step 3, when Downloader tries to install Steady TV, the TV
stops and asks for permission. Choose **Settings**, switch **Downloader** on, press **Back**,
and the install carries on.

Only if your TV doesn't ask, turn it on by hand (menu names vary by TV and software version):
- **Fire TV:** Settings › My Fire TV › Developer options › Install unknown apps › Downloader › ON.
  No Developer options? Settings › My Fire TV › About, highlight the device name, press OK 7 times.
- **Google TV:** Settings › Apps › Security & restrictions › Unknown sources › Downloader › ON.

## 3. Download and install Steady TV

1. Open **Downloader**. Allow it access to files if asked.
2. In the address box, type exactly:

   ```
   https://github.com/thejones-01/steady-tv-releases/releases/latest/download/steady-tv.apk
   ```

3. Press **Go**. When the download finishes, choose **Install**, then **Done**
   (not Open, if you want to delete the download).
4. Downloader offers to **Delete** the file. Choose Delete; it's no longer needed.

## 4. First start

1. Open **Steady TV** from your apps (Google TV: Apps tab / Your apps; Fire TV: Apps › the
   squares icon). Hold OK on it to move it to the front.
2. It opens **Settings**. Enter your **portal address** and **MAC address**.
   **Serial number:** if your provider's current app (or box) shows a serial next to the MAC,
   copy it exactly. Taking a photo of that screen helps. Otherwise leave it blank.
   Device ID: leave blank. Then press **Save & test**.
3. Back goes to the TV guide.

## Updates

Steady TV checks for updates by itself. When one is out it shows **Update available**:
choose **Install now**.

The first time only, it asks permission to install updates:
1. Choose **Open settings**. The TV shows a list called **Install unknown apps**.
2. Move down to **Steady TV**, press **OK** to turn it on, then press **Back**.
   Other apps in that list (such as **Captive Portal Login**, a built-in part of the TV)
   are not being installed: it's just a list of switches. Leave them off.
3. Steady TV carries on with the download. The TV then asks **"Do you want to update this app?"**
   Careful: **Cancel** is highlighted at first. Press **Left** to **Update**, then **OK**.

You can also check any time in Settings › **Check for updates**.

## Using it

- **Hold OK** anywhere for the menu (favorites, categories, audio and subtitles, stream info).
- Text too small or too big? **Hold OK › Interface size**: Small, Medium, or Large (a bigger TV guide
  for reading from across the room).
- **Back** never leaves the app; use the **Home** button to exit.
- In the guide, **OK** once shows a preview, **OK** again watches the channel.
- **Back** from a show keeps it playing in the corner. Press **Right** to the end of the guide to find
  **Back to (show)**, then **OK**.
- **Back** in the guide goes to the top bar. **Categories** there has Favorites, Recently watched and
  every category.
- To put your local channels first: **Settings › Channels to list first** (each TV keeps its own).
