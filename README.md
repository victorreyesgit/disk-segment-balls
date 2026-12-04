# Balls of a disk-plus-segment measure in R^3

Interactive visualisation (Three.js, single `index.html`). The measure is a uniform unit disk in the xy-plane (weight a) plus a uniform stick from its centre (weight b = 1 − a), tilted by θ. The page shows:

- **Forward:** the smallest ball around c that holds mass p.
- **Reverse:** every c whose forward ball contains x.
- **p-occurrence / p:** O(x)/p = μ(R_p(x))/p on the disk and the stick (its mean over μ is exactly 1), with an exact closed-form value at the centre.

At the centre, as p → 0, O/p tends to 1 for θ < 90° and to 3/2 at θ = 90° (2 with the stick on both sides).

Live page: https://victorreyesgit.github.io/disk-segment-balls/
Part of [Visualizing Proximity](https://victorreyesgit.github.io/Research/).
