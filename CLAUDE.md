# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Jupyter notebooks that work through the math in *Deep Learning* by Goodfellow, Bengio & Courville. Each book chapter gets its own directory (e.g. `chapter2_linear_algebra/`). There is no package, build system, or test suite — only `.ipynb` files using `numpy` and `matplotlib`.

## Notebook triad convention

Every topic is written as three notebooks that share a base name:

- `<topic>.ipynb` — the lesson: Markdown explanation of the book's concepts plus runnable NumPy demos. Outputs are committed.
- `<topic>_practice.ipynb` — exercises. Opens with a header naming the lesson notebook it follows, then numbered `## N. Title` sections: a Markdown prompt followed by a code cell with `# TODO:` stubs (values set to `None`, loop bodies left as `pass`). **Outputs are left empty.**
- `<topic>_solutions.ipynb` — mirrors the practice notebook's section numbers and titles exactly. Markdown shows hand-worked steps; code cells hold the completed implementations. Outputs are committed.

When adding or editing a topic, keep the three files consistent: same problem numbering, same inputs, same notation as the lesson. Practice problems should rely only on concepts already introduced in the lesson notebook.

## Writing conventions

- Math is LaTeX inside Markdown cells (`$...$` inline, `$$...$$` display), using the book's notation: vectors as `\vec{x}`, norms as `\|\vec{x}\|_p`, transpose as `^T`. Check that expressions actually render in Jupyter — a past commit had to fix an unrendered LaTeX expression.
- Code cells start with `import numpy as np` and check hand calculations with NumPy (e.g. `np.linalg.norm(x, ord=p)`).
- Notebooks use the `python3` (ipykernel) kernelspec.

## Running / validating notebooks

```bash
jupyter notebook chapter2_linear_algebra/norms.ipynb        # open interactively
jupyter nbconvert --to notebook --execute --inplace <path>  # re-run a lesson/solutions notebook and save outputs
jupyter nbconvert --to notebook --execute --stdout <path> > /dev/null  # check a notebook runs without saving
```

Don't execute-in-place practice notebooks: their outputs must stay empty, and their `None` stubs may raise errors by design.

Environment note: the Python at `~/ai/bin` has arm64-only NumPy, but the shell may run under x86_64 (Rosetta). If `import numpy` fails with an "incompatible architecture" error, prefix commands with `arch -arm64` (e.g. `arch -arm64 jupyter nbconvert ...`).
