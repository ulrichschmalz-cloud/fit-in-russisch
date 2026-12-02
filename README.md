[README.md](https://github.com/user-attachments/files/35724706/README.md)
# Fit in... Russisch – interaktive Übungen

Statische Web-App zu den 40 Lektionen und 5 Klausuren des Lehrgangs „Fit in... Russisch“ (Ulrich Schmalz).

## Veröffentlichen (GitHub Pages)
1. Repository **fit-in-russisch** im Konto `ulrichschmalz-cloud` anlegen (öffentlich).
2. `index.html`, `data.js` und diese README hochladen.
3. Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
4. Nach ca. 1 Minute ist die App erreichbar unter
   https://ulrichschmalz-cloud.github.io/fit-in-russisch/
   – genau diese Adresse ist in allen QR-Codes der PDFs hinterlegt.

## Adressen
- `?l=7` – Lektion 7 (Hören, Vokabeln, Quiz, Übungen, Diktat, Kultur)
- `?v=7` – Kultur-Video zu Lektion 7 (QR im Kulturteil)
- `?x=Z1`, `Z2`, `Z3`, `UK`, `AK` – Hörteile der Klausuren

## Original-Videos fest verlinken
Standardmäßig öffnet `?v=N` eine YouTube-Suche mit einem russischen Suchbegriff.
Wer ein bestimmtes Video festlegen möchte, trägt in `data.js` bei der Lektion die YouTube-ID ein:
`"video_id":""` → `"video_id":"dQw4w9WgXcQ"` (Beispiel-ID ersetzen). Dann wird das Video direkt eingebettet –
die QR-Codes im PDF bleiben gültig.
