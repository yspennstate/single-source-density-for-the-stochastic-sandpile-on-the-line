# Single-source density for the stochastic sandpile on the line

**Yitzchak Shmalo**

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [Notation](main.pdf#page=14)

Start with a pile of n particles at the origin of the integer line. A site with at least two particles can send out two, each independently to a uniformly chosen neighbor. When the pile stabilizes, what fraction of the sites it visited hold a particle?

The fraction converges in probability to a constant ρ satisfying

**4/5 < 9,015/11,264 ≤ ρ < 49/50.**

The two endpoint distances divided by n both converge to 1/(2ρ). Section 4 gives the bounds. The lower estimate uses an extra choice after a missed target. For the upper estimate we count the distinct states reached by each prescribed sequence of increments.

Section 8 identifies ρ with the limiting stationary density in the [driven interval model](https://github.com/yspennstate/total-variation-cutoff-for-the-stochastic-sandpile-on-an-interval). This establishes the single-source limit and one equality in [Conjecture 5.6 of Campailla, Kaiser, Sava-Huss and Überbacher](https://arxiv.org/pdf/2612.07571#page=23). Equality with the critical density for fixation remains open.

## Reading and building the paper

The final table gives a meaning for each symbol in context. The section number links to the start of that part of the proof. The page number links to the passage introducing the notation.

Compile `main.tex` with pdfLaTeX until cross-references and column widths stabilize. The accompanying notation metadata refers to the supplied PDF. A local build can differ at the byte level.
