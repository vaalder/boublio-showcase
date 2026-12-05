<p align="center">
  <img src="carrot.svg" alt="BouBlio" height="220">
</p>

<h1 align="center">BouBlio</h1>

<p align="center">
  <strong>A personal scientific literature watch you scroll like a Reels feed.</strong><br>
  <a href="https://boublio.eu">boublio.eu</a> · private source code
</p>

---

Hundreds of papers come out every day in any research field. BouBlio fetches them, **scores
them against your own keywords**, and shows you the most relevant ones one at a time, full
screen, with their figure, their abstract and a link to the paper. Swipe up for the next one, tap
the bookmark to keep it in your reading list.

<p align="center">
  <img src="screenshot-feed.png" alt="A paper in the BouBlio feed, with its score and abstract" width="420">
  &nbsp;
  <img src="screenshot-reading-list.png" alt="The BouBlio reading list" width="420">
</p>

## What BouBlio does

- **Automatic collection** of new papers from [CrossRef](https://www.crossref.org/), based on a
  search query defined by each account.
- **A score for every paper**: each keyword has a weight, it counts double in the title, and the
  score doubles when the paper appears in a trusted journal. For a preprint that has since been
  published, the publishing journal is what counts.
- **A full-screen feed** showing each paper's figure, plus a history of what you've already seen.
- **A weekly AI digest** of your reading list every Monday: key points and connections between
  papers, with clickable references to each one.
- **Notifications** when the digest is ready or when new papers arrive.
- **An installable app** on the home screen (iPhone and Android), no app store needed.
- **Quick start**: at sign-up, importing your Zotero library suggests keywords and journals
  automatically.
- **Multi-account**: everyone has their own keywords, journals and lists, synced across their
  devices; new accounts are approved by an administrator.

## How it works

```mermaid
flowchart LR
    A[CrossRef] -->|account query| B[Collection<br>Python]
    B -->|keyword and<br>journal scoring| C[(Account<br>papers)]
    C --> D[Web app<br>PWA]
    C -->|weekly<br>reading list| E[AI digest<br>Gemini]
    E --> D
    F[Server cron] -->|auto collection,<br>Monday digest| B
    F --> E
    F -->|encrypted Web Push| G[Notifications<br>iPhone · Android]
```

## Under the hood

- **Front end**: a single HTML/CSS/JavaScript page, no framework, installable as a PWA (service
  worker and manifest).
- **Back end**: framework-free PHP on shared hosting; CrossRef collection in Python.
- **Web Push notifications written in plain PHP**, with no library and no third-party service:
  - messages are encrypted per RFC 8291 (aes128gcm) and requests are signed with ES256 (VAPID);
  - verified by an offline test that reproduces the RFC's official example byte for byte.
- **AI (Google Gemini)**, using each user's own API key:
  - the model cites papers by number, and the server itself swaps each number for the real DOI,
    so the model can never invent a link;
  - when the service is overloaded, retries are scheduled automatically.
- **Reliability**:
  - collection respects CrossRef's rate limits;
  - a crashed collection is detected and never leaves the app stuck;
  - secrets stay out of the repository.

---

<p align="center"><sub>Personal project · source code is not public</sub></p>
