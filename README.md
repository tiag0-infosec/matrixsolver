# Matrix Solver — Linear Algebra Calculator
> An educational tool for performing matrix operations with step-by-step explanations for every calculation.

---

## What is Matrix Solver?

Matrix Solver is a single-file web application that performs the most common **linear algebra operations** — addition, multiplication, inverse, determinant, and more — while showing a detailed, step-by-step breakdown of the process behind each result.

It was built not just to give you the answer, but to help you **understand how and why** each operation works. Ideal for students, teachers, or anyone learning linear algebra.

---

## Features

- 11 matrix operations supported
- Step-by-step explanation for every result
- Matrix sizes from 1×1 up to 6×6, configurable per matrix
- English, Turkish, Spanish and Portuguese language support (us / 🇹🇷 / 🇪🇸 / 🇧🇷)
- Works as a PWA — installable on mobile home screen with its own icon
- No dependencies, no build step — pure HTML, CSS, and JavaScript
- Built with Claude AI

---

## Supported Operations

| Operation | Description |
|---|---|
| `A + B` | Matrix addition |
| `A − B` | Matrix subtraction |
| `A × B` | Matrix multiplication |
| `k · A` | Scalar multiplication |
| `Aᵀ` | Transpose |
| `det(A)` | Determinant (Laplace cofactor expansion) |
| `A⁻¹` | Inverse (Gauss-Jordan method) |
| `rank(A)` | Rank (Gaussian elimination) |
| `tr(A)` | Trace |
| `Ax = b` | Linear system solver |
| `Aⁿ` | Matrix power |

---

## How to Use

1. **Choose an operation** from the button grid at the top
2. **Set the matrix size** using the rows and columns controls
3. **Enter your values** in the matrix cells
4. Press **Calculate**
5. Read the **step-by-step breakdown** below the result

For operations that require two matrices (A + B, A − B, A × B), a second matrix input will appear automatically.

---

## Installing as a Mobile App (PWA)

Matrix Solver supports being added to your home screen as a Progressive Web App.

**On iOS (Safari):**
1. Open the file in Safari
2. Tap the Share button
3. Select "Add to Home Screen"
4. Confirm — the Matrix Solver icon will appear on your home screen

**On Android (Chrome):**
1. Open the file in Chrome
2. Tap the menu (⋮)
3. Select "Add to Home Screen"

---

## Project Structure

```
matrix-solver/
└── index.html   # The entire application — HTML, CSS, and JS in one file
```

---

## Customization

All styles are defined with CSS custom properties at the top of the file, making it easy to adjust colors, fonts, and spacing:

```css
body {
  --accent: #f0eb9e;   /* Main accent color */
  --bg: #0a0a0f;       /* Background */
  --surface: #111118;  /* Card/surface color */
}
```

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). No polyfills needed.

---

*Concept by [Tiago de Souza](https://github.com/tiag0-infosec)*
