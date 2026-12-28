# 🎨 Mosaipix — Pixel Art Studio

Mosaipix est une application Next.js responsive dédiée au pixel art. Elle permet de partir d'un modèle, d'une image locale ou d'une description textuelle, puis de colorier, personnaliser et exporter le résultat directement dans le navigateur.

## Développement moderne

```bash
npm install
npm run dev
```

Ouvrez ensuite `http://localhost:3000`.

## Déployer sur Vercel

1. Importez le dépôt depuis le tableau de bord Vercel.
2. Vercel détecte automatiquement Next.js et exécute `npm run build`.
3. Cliquez sur **Deploy** : aucune variable d'environnement n'est requise.

Le fichier `vercel.json` documente explicitement la commande de build.

---

## Ancien prototype Streamlit

Le prototype Python a été retiré de `main` le 28/12/2026. Son service Render (`pixelart-coloriage`) est suspendu, pas supprimé ; il servait le commit `5e0ae99`. Le dernier code avant retrait reste sur la branche `archive/streamlit-prototype` (commit `96e6629`) :

```bash
git fetch origin archive/streamlit-prototype
git switch archive/streamlit-prototype
```

Retour en arrière : annuler le commit d'archivage (`git revert`), puis « Resume » dans Render. Avant toute réouverture au public, mettre à jour les dépendances Python (Pillow 13.0.0 est visé par GHSA-rr9w-vmjp-9cg9).

---

## 🤝 Contribuer

Les idées, suggestions ou pull requests sont les bienvenus !  
Tu peux aussi ouvrir une issue pour proposer une nouvelle fonctionnalité.

---

## 📄 Licence

MIT — Libre de l'utiliser, le modifier, le partager 🙌
