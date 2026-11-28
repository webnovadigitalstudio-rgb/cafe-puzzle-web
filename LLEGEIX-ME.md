# Cafè Puzzle · web de proposta

Web d'una pàgina en català (`/`) i castellà (`/es/`), feta el 28/11/2026 per ensenyar-la al negoci. Publicada amb GitHub Pages: https://webnovadigitalstudio-rgb.github.io/cafe-puzzle-web/

## Dades del negoci
Carrer del Cardenal Reig, 4, 08028. Tel. 93 447 27 17 i 677 63 61 83 (el de la bio d'Instagram; l'Associació Les Corts Comerç posa 677 363 183). IG @puzzlecafebcn. 4,2 a Google.

## D'on surt cada cosa
- Carta completa amb preus: la seva carta digital de Damm (cartadigital.barmanagerapp.com/site/index/show/PUZZLECAFE), traduïda al català a mà
- Fotos: terrassa (Google Maps) i magdalenes (Instagram)
- Cerveses i còctels amb preus: la seva carta digital de Damm
- Comerç associat a Les Corts Comerç 08028 (les-corts.com)
- Transport (metro, bus i Bicing): parades d'OpenStreetMap; els minuts a peu són aproximats (80 m per minut)

No s'ha inventat res: ni preus, ni horaris, ni opinions. El que falta surt a la web com a espai pendent o amb un enllaç per trucar.

## Pendent de confirmar amb el client
- [ ] Horari de diumenge a divendres (només sabem el de dissabte, 8:00–23:00)
- [ ] Quin és el mòbil bo (677 63 61 83 o 677 363 183)
- [ ] Fotos de plats i de l'interior
- [ ] Avís legal i privacitat

## Com editar-la
- El text és a `src/pagina.html`, amb les dues llengües juntes: `[[text en català||texto en castellano]]`.
- Després d'editar: `python build.py` genera `index.html` (català) i `es/index.html` (castellà).
- Commit + push a `main` i GitHub Pages la torna a publicar sola en un minut.
- `assets/base.css` i `assets/base.js` són la base comuna (menú, horari amb «obert ara», galeria, formularis).
- Té `noindex` fins que el client l'aprovi: treure `<meta name="robots" content="noindex">` de `src/pagina.html`.
