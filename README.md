# Anxious–Safe Index

A small, open-source self-monitoring tool for anxiety. Inspired by the Fear & Greed Index: one overall score, plus a breakdown of what contributes to it.

- Define your own sources of anxiety (up to 8) and how strongly each usually affects you (weight).
- Record a daily check-in with an optional note.
- Review a calendar and a trend chart over 14, 30 or 90 days.

**Live demo:** https://vorTau9.github.io/anxious-safe-index/

## Privacy

- No account, no server, no analytics, no cookies, no network requests made by the app.
- Data is stored only in your browser (localStorage). Clearing site data deletes it.
- Use **Sources → Show export** to back up your data as text and **Import** to restore it.

## Run locally

The whole app is one file, `index.html`. Download it and open it in a browser. Optionally, from a terminal in that folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## How the score works

`index = 100 − (sum of intensity × weight) / (sum of 10 × weight) × 100`

0 means maximum anxiety load, 100 means none. Each source's share of the load is its intensity × weight divided by the total.

## Disclaimer

This is a self-reflection and monitoring aid. It is not a diagnostic or treatment instrument and does not replace professional care.

## License

MIT
