# Leasingoverblik.dk – data om privatleasing i Danmark

Åbne data fra [Leasingoverblik.dk](https://leasingoverblik.dk/), et uafhængigt prisindeks for privatleasing i Danmark. Tallene bygger på de privatleasingpriser, bilimportørerne selv offentliggør, målt hver morgen siden 19. juli 2026.

*Open data on private car leasing prices in Denmark (Danish column names). Daily measurements of importer-published offers since 19 July 2026. Licence: CC BY 4.0.*

## Filer

| Fil | Indhold |
| --- | --- |
| `data/leasingindeks.csv` | Leasingindekset dag for dag (100 = 19. juli 2026). Kædet prisindeks på præcis de samme aftaler. |
| `data/standardkurv.csv` | Billigste aftale pr. model ved 15.000 km om året – grundlaget for markedets nøgletal. |
| `data/alle-aftaler.csv` | Alle aktuelle aftaler med ydelse, førstegangsydelse, kendte gebyrer, totalpris, gennemsnitlig månedspris, nypris og karakter. |
| `data/prisaendringer.csv` | Målte prisændringer på samme aftale med uændrede vilkår (to faktiske målinger). |
| `data/elbilafgift-2027.csv` | Elbil-varianter med beregnet registreringsafgift 2026 og 2027. |
| `arkiv/<år-måned>/` | Udtræk fra månedens sidste måling. Mappen for indeværende måned er foreløbig. |

Alle CSV-filer er UTF-8 med semikolon som skilletegn og komma som decimaltegn (dansk Excel).

## Vigtige begreber

- **Gennemsnitlig månedspris** (`gns_maanedspris_kr`): ydelser, førstegangsydelse og kendte gebyrer fordelt over aftalens måneder.
- **Annonceret ydelse** (`annonceret_ydelse_kr`): den månedlige ydelse, udbyderen viser.
- **Karakter A–E**: årlig leasingpris i procent af vejledende nypris, bygget på FDM's 15 %-tommelfingerregel.
- **Leasingindekset**: geometrisk gennemsnit af prisændringer på samme aftale pr. model, derefter gennemsnit over modellerne, kædet dag for dag.

Hele metoden og forbeholdene: https://leasingoverblik.dk/metode.html

## Dækning og forbehold

Data dækker de mærker, Leasingoverblik måler (se https://leasingoverblik.dk/datadaekning.html) – ikke alle tilbud i Danmark. Tesla læses normalt én gang om ugen, de øvrige mærker hver morgen. Priser kan være ændret, siden de blev målt. Tidligere måneder kan blive rettet, hvis en fejlmåling trækkes tilbage; rettelser står i metodens ændringslog.

## Licens og kildeangivelse

Creative Commons Navngivelse 4.0 International (CC BY 4.0). Du må dele og bearbejde data, også kommercielt, når du angiver kilden:

> Kilde: Leasingoverblik.dk · [målingens dato] · CC BY 4.0

gerne med link til https://leasingoverblik.dk/.

## Opdatering

De nyeste tal ligger altid på https://leasingoverblik.dk/data/ og opdateres hver morgen. Dette arkiv opdateres ved månedsskifte.

Seneste opdatering: 1. januar 2027 (data fra målingen 2027-01-01; månedsarkiv 2026-12 lagt op). Noten om rettelser nedenfor er fra 27. december 2026.

Nyt siden sidst: `alle-aftaler.csv` har fået kolonnen `aarlig_pris_pct_af_nypris_ved_15000_km`, og `elbilafgift-2027.csv` har fået `forbehold_afgift_2027`. Begge står sidst i filen.

Månedsarkiv:

- [2026-12](arkiv/2026-12/) – det endelige decembertal for Leasingindekset (99,94 den 31. december, −0,48 % i måneden) står i `leasingindeks-endelig.json`. Kolonnen `senest_set` viser, hvornår prisen sidst er læst: 46 Toyota-aftaler og 54 BMW-aftaler er fra 28. december, og begge mærker kom med nye priser lige efter.
- [2026-11](arkiv/2026-11/) – det endelige novembertal for Leasingindekset (100,18 den 30. november, +0,48 % i måneden) står i `leasingindeks-endelig.json`.
- [2026-10](arkiv/2026-10/) – bygger på målingen 26. oktober 2026. Udgivelsen stod stille 27.–31. oktober, så der findes ingen senere oktoberudtræk. Det endelige oktobertal for Leasingindekset (99,70 den 31. oktober, −0,22 % i måneden) står i `leasingindeks-endelig.json` og i `data/leasingindeks.csv`.

### Rettet siden

Arkiverne 2026-10 og 2026-11 er ikke ændret. De viser tallene, som de blev offentliggjort. Tre ting er siden rettet i de løbende tal på https://leasingoverblik.dk/data/:

- **Leasingindekset** blev regnet om 26. og 27. december 2026. Oktober er nu 99,66 (før 99,70), og november er 100,42 (før 100,18).
- **MG4 EV, MGS6 EV og MG Cyberster** står i arkiverne med 36 måneder, men aftalerne løber i 48. Derfor er `totalpris_kr` for lav og `gns_maanedspris_kr` for høj på dem. `annonceret_ydelse_kr` er rigtig.
- **30 Hyundai-aftaler mangler i begge arkiver**, fordi vi ikke fik dem læst: 25 på Inster med 9.995 kr. ved start og 5 på Ioniq 5 4WD Ultimate med 29.995 kr. ved start. I 2026-11 mangler også 4 aftaler på Toyota Urban Cruiser med forhjulstræk. Alle er med igen fra 27. december 2026. Leasingindekset ovenfor er regnet med Urban Cruiser; Hyundai-aftalerne ændrer det ikke.

Baggrunden står i metodens ændringslog: https://leasingoverblik.dk/metode.html#aendringer
