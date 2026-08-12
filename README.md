<p align="center">
  <img src="assets/banner.jpg" alt="" width="100%">
</p>

<h1 align="center">ArtQueue</h1>

<p align="center">
  <b>Queue images from a gallery and download them into a folder you chose.</b><br>
  With optional AI sorting, so they land somewhere sensible instead of all in one heap.
</p>

<p align="center">
  <img alt="Chrome" src="https://img.shields.io/badge/Chrome-2b2b3d?style=for-the-badge">
  <img alt="Price: free" src="https://img.shields.io/badge/price-free-7C3AED?style=for-the-badge">
</p>

<p align="center">
  <a href="https://github.com/valerie-4659/artqueue-app/wiki">Wiki</a> ·
  <a href="https://github.com/valerie-4659/artqueue-app/issues">Report a problem</a>
</p>

---

## The problem

Right-click, Save as, pick a folder, rename, repeat. Forty times. And at the end everything is in Downloads with names like `dd8f2a1b.jpg`, so you have a folder full of pictures you cannot find again.

This queues them instead. Click what you want while you browse, and the extension downloads them in the background into the folder you picked — sorted, if you let it.

## What it does

**Queue as you browse.** Click a marked link and it joins the queue; a badge on the link tells you what state it is in. Nothing interrupts your scrolling.

**Straight into your folder.** You choose a directory once, and files are written there — not into Downloads. Subfolders and all.

**Optional AI sorting.** With a Grok key, each image is classified before it is saved and filed under `references/` by what it actually is: landscape, abstract, or characters with a rating and a person count. You define the tag priority lists, so the folder choice is predictable rather than whatever the model thought of first.

**Works on more than one site.** DeviantArt and sta.sh, CivitAI, and luscious.net.

**It recovers by itself.** Chrome drops folder permission after a restart; opening the extension popup re-grants it silently and retries whatever failed.

## Install

There is no Web Store listing. The extension is loaded from a folder:

1. Download the latest release and unzip it
2. Open `chrome://extensions/`
3. Turn on **Developer mode** (top right)
4. **Load unpacked** → select the unzipped folder
5. Open the extension and pick the folder to download into

> Builds are not published here yet — this page is where they will land.

## Honest notes

**Downloads are real files and AI sorting costs real credits.** Classification calls the xAI API with your own key; without a key the extension still downloads, just without sorting.

**The popup does the writing.** While it is open, files are written through it — that is not decoration, it is how Chrome's permission model works here. If a download fails with a red `!` badge, open the popup and it retries.

**It reads pages, not APIs.** When one of the supported sites redesigns, link detection breaks until it is fixed.

## Privacy

No account, no server of ours, no telemetry. The queue and your settings live in the browser's own storage, and files go only where you pointed them.

The one outbound request is to the xAI API, and only when AI sorting is switched on: the image is sent to be classified. If that is not something you want, leave it off — everything else works without it.

## Something broken?

[Open an issue](https://github.com/valerie-4659/artqueue-app/issues/new) with your browser, the extension version, the site you were on, and what the badge said. The popup has a debug log that shows every classification attempt; its last lines are the useful attachment.

## About this repository

This is where the releases, the wiki and the issue tracker live. The source is not public.

The extension was called **DeviantArt Downloader** until it grew past the one site.

---

<p align="center"><sub>Built by Valerie</sub></p>
