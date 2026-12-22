# Seminar Talks

Notes for seminar presentations I gave when I was attending the University of Western Ontario as an MSc student. Each folder contains the compiled PDF of the notes and its LaTeX source.

| Talk | Course | Date | Topics |
|---|---|---|---|
| [The Fundamental Group](Presentation%20on%20the%20Fundamental%20Group/Presentation%20on%20the%20Fundamental%20Group.pdf) | Math 9021A: Topology | November 2021 | Paths and homotopy, the fundamental group, examples ($\mathbb{R}^n$, $S^1$, $S^2$), induced homomorphisms, simple connectedness, the Seifert–Van Kampen theorem |
| [Knot Theory](Presentation%20on%20Knot%20Theory/Presentation%20on%20Knot%20Theory.pdf) | Math 9052B: Algebraic Topology | April 2022 | Knots and links, crossing number, tricolorability, knot groups and the Wirtinger presentation, the Alexander–Conway polynomial |
| [Group Cohomology](Presentation%20on%20Group%20Cohomology/Presentation%20on%20Group%20Cohomology.pdf) | Math 9140L: Representation Theory of Finite Groups | August 2022 | Cochain complexes and long exact sequences, group cohomology, Ext and Tor, dimension shifting, Shapiro's lemma, Galois cohomology |

## Building from source

Each `.tex` file is self-contained and compiles with `pdflatex` (make sure to run it twice so references resolve). The knot theory and fundamental group notes draw their diagrams with TikZ, which is included in any standard TeX distribution and on Overleaf.
