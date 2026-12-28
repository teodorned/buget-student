# Bugetul de Student & Monitorul de Vicii

## Problema
Nu știu cât cheltuiesc pe lucruri mici și inutile (cafele, snacks, țigări, livrări, impulsuri) și cât aș putea economisi real dacă aș renunța la ele.

## Utilizatori
Eu și colegii de cămin/facultate care vor să-și țină bugetul sub control într-un mod amuzant.

## Funcționalități
- [obligatoriu] Adăugare rapidă a unei cheltuieli (sumă, categorie, tip: esențială vs. viciu/inutilă, dată, notiță)
- [obligatoriu] Înregistrare „tentație evitată” (am rezistat viciului -> intră la bani economisiți)
- [obligatoriu] Echivalență fun pentru banii economisiți / cheltuiți pe vicii (ex: 1 masă la cantină = 18 lei, 1 cafea = 12 lei, 1 shaorma = 32 lei — prețuri editabile)
- [obligatoriu] Grafic lunar cu cheltuieli pe categorii și comparație Esențiale vs. Vicii (Chart.js)
- [obligatoriu] Persistarea datelor în browser (`localStorage`) + Export/Import CSV
- [poate] Obiectiv lunar de economisire cu bară de progres
- [poate] Notificare/banner motivațional când deschid aplicația cu totalul economisit

## Date
Date proprii, introduse manual de utilizator sau importate din CSV. Nu se trimit pe niciun server extern.

## Nu face
Conturi de utilizator, conectare automată la banca reală, aplicație nativă de mobil (doar web responsive).

## Gata înseamnă
Pot deschide linkul de pe telefon, adaug în sub 10 secunde un viciu evitat (ex: 15 lei) și văd instant că am economisit echivalentul a ~0.8 mese la cantină, iar datele rămân acolo după refresh.
