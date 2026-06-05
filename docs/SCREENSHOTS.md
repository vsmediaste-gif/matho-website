# 📸 Screenshots Guide — Guide des captures

> Quelle capture mettre dans chaque emplacement référencé par les README ?
> Recommandé : 1080 × 2400 (résolution Pixel moderne) ou 1290 × 2796 (iPhone 15).

## 📁 Emplacement

Toutes les images vont dans :
```
docs/screenshots/
```

## 📋 Liste exhaustive (référencées par README.md / README.fr.md / README.ar.md / README.es.md)

### Bloc principal — 9 captures de feature

| Fichier | Quoi capturer |
|---|---|
| `home.png` | Écran d'accueil avec Quick Access Strip et tuiles Dashboard |
| `exercise.png` | Un exercice freeInput en cours (avec clavier numérique visible) |
| `badges.png` | Page Badges avec quelques badges débloqués |
| `duel.png` | Écran Math Duel en cours (mi-partie, score visible) |
| `ar_hunt.png` | AR Treasure Hunt avec un coffre flottant et HUD |
| `coop.png` | Lobby Matho Coop avec code 4 chiffres bien visible |
| `snap.png` | Snap & Learn — soit la vue empty avec hero 🤖, soit le résultat IA avec explication |
| `parent.png` | Espace Parent Dashboard avec Insight + Contract actif |
| `rescue.png` | Mission Sauvetage — phase intro avec explication carry-over par exemple |

### Bloc langues — 4 captures

| Fichier | Quoi capturer |
|---|---|
| `lang_fr.png` | N'importe quel écran (Home recommandé) en français |
| `lang_en.png` | Même écran en anglais |
| `lang_ar.png` | Même écran en arabe (montre le RTL) |
| `lang_es.png` | Même écran en espagnol |

## 🎬 Comment capturer

### Android (recommandé)
1. Active les options développeur (7 tap sur build number)
2. Active « Afficher les taps » (optionnel, pour démos)
3. Bouton power + volume bas
4. Image dans `Pictures/Screenshots/`

### Émulateur Android Studio
1. Lance l'émulateur
2. Sidebar → caméra icon → Save
3. Renomme et déplace vers `docs/screenshots/`

### Astuces qualité

- 📐 **Format vertical** uniquement (portrait 1080×2400 ou similaire)
- 🖼️ **PNG** (pas JPG — qualité supérieure pour UI)
- 📏 **Largeur cohérente** entre captures (sinon l'alignement HTML casse)
- 🎨 **Mode clair** pour le bloc principal, optionnel pour les langues
- ⚖️ **Données réalistes** — pas de « test test » dans le prénom ; utiliser « Marie », « Yusuf », « Maria », « Sofia »
- 🚫 **Pas de barre de notif** visible (utiliser le mode démo si possible)

## 📦 Variantes optionnelles (non référencées)

Si tu veux étoffer plus tard :

- `dashboard_full.png` — Dashboard scrollé complet
- `settings.png` — Settings avec Hero Card visible
- `victory_duel.png` — Écran de victoire Math Duel avec confettis
- `flashcards_pdf.png` — Aperçu du PDF généré
- `board_game_pdf.png` — Aperçu du plateau imprimé
- `coop_playing.png` — Coop en cours de partie avec compteur live
- `rescue_validation.png` — Mission Rescue phase validation Q1/3
- `parent_gate.png` — Math gate parental (47 × 14 = ?)

## 🚀 Workflow recommandé

```bash
# 1. Crée le dossier
mkdir -p docs/screenshots

# 2. Capture sur le téléphone
# (utilise les noms exacts ci-dessus)

# 3. Copie vers le projet
adb pull /sdcard/Pictures/Screenshots/  docs/screenshots/

# 4. Renomme selon la liste
# (à la main, ou avec un script de batch rename)

# 5. Vérifie en local
# Ouvre README.md dans VS Code → preview → toutes les images doivent s'afficher

# 6. Commit
git add docs/screenshots/
git commit -m "Add screenshots for README"
git push
```

## 💡 Pour aller plus loin

Si tu veux un GIF/MP4 de démo plutôt que des screenshots statiques :
- 📹 **Outil recommandé** : `scrcpy` (Mac/Linux/Win) ou Android Studio Screen Record
- 📦 **Conversion en GIF** : `ffmpeg -i demo.mp4 -vf "fps=15,scale=400:-1" demo.gif`
- 📍 **Emplacement** : `docs/screenshots/demo.gif`
- 🔗 **Référence dans README** : `<img src="docs/screenshots/demo.gif" width="300"/>`

---

© 2026 VS MEDIA · Prof. Ayyoub EL HAJJI
