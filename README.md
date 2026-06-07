# Formal GitHub Pages Portfolio

A static portfolio website recreated from the referenced structure, but restyled into a plain black-white-grey corporate layout.

## Files

```txt
.
├── index.html
├── bai1.html
├── bai2.html
├── bai3.html
├── bai4.html
├── bai5.html
├── bai6.html
├── style.css
└── images/
    ├── bai1.pdf
    ├── bai2.pdf
    ├── bai3.pdf
    ├── bai4.pdf
    ├── bai5.pdf
    └── bai6.pdf
```

## What to edit

Search for `// TODO:` in the HTML files.

Marked places:

- self intro in `index.html`
- footer in `index.html` and all `bai*.html` pages
- PDF embed paths in each `bai*.html` page

## Deploying

1. Create a public GitHub repository, for example `portfolio`.
2. Put all these files in the repository root.
3. Go to `Settings -> Pages`.
4. Choose `Deploy from a branch`, branch `main`, folder `/root`.
5. Your site will be available at:

```txt
https://yourusername.github.io/portfolio/
```

## Replacing PDFs

Replace the placeholder files inside `images/` with your actual PDFs, keeping the same names:

```txt
images/bai1.pdf
images/bai2.pdf
images/bai3.pdf
images/bai4.pdf
images/bai5.pdf
images/bai6.pdf
```

Or change the file names in the corresponding `bai*.html` pages where `// TODO: PDF file` is written.
