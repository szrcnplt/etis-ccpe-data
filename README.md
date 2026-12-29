# Data for "ETIS: An Exact-Tangent-Informed Solver for GPU-Native RANS. Nonlinear Multigrid versus Newton-Krylov with Bitwise Reproducibility"

S. Canpolat, O. Küçükoğlu, N. Sezer-Uzol, Department of Aerospace Engineering, Middle East Technical University, Ankara, Türkiye.
Submitted to *Concurrency and Computation: Practice and Experience*. Contact: sezer.canpolat@metu.edu.tr

This repository holds the numbers behind the paper's tables and figures and two of its case files. The solver's source code is not included.

## Contents

| Folder | What it holds |
|---|---|
| `tables/` | The paper's Tables 1 to 15 as CSV, as printed (rounded) |
| `measurements/` | The measured values behind the tables, unrounded |
| `histories/` | Convergence histories on NASA's ONERA M6 grids: one row per step or cycle |
| `figures/` | The plotted data of the field and section figures |
| `cases/` | Solver input files of the multigrid runs on L4 and L3 |

## From the paper to the files

| In the paper | Files |
|---|---|
| Tables 5, 7, 9; Figure 10 | `measurements/times_m6_nasa_nmg_nk.csv` |
| Figure 12 (all solvers) | `measurements/times_m6_nasa_all_solvers.csv`, `histories/` |
| Table 4, Figure 9 | `measurements/memory_m6_nasa_L3.csv` (Figure 9's parts; Table 4 also in `tables/table04.csv`) |
| Table 6, Figure 11 | `measurements/multi_gpu_m6_nasa_L2.csv` |
| Tables 13, 14 | `measurements/engineering_stop_own_family.csv` |
| Table 15 | `measurements/meanflow_and_model_eight_orders.csv` |
| Table 2 | `measurements/file_hashes.csv` (SHA-256 of the compared files) |
| Late rates (Table 3, Section 6.5) | `measurements/late_rates.csv` |
| Section 5.4 (SU2) | `measurements/su2_and_etis_times.csv` |
| Figure 4 | `figures/fig04_agglomerates.csv` (counts) |
| Figure 5 | `histories/m6_nasa_L4_nmg.csv` |
| Figure 6 | `figures/fig06_ritz_vectors.csv` |
| Figure 7 | `figures/fig07_smoother_ritz_values.csv` |
| Figure 8 | `figures/fig08_distance_to_converged_state.csv` |
| Figure 13 | `histories/m6_nasa_L2_nmg.csv` |
| Figures 16, 17 | `figures/fig16_*.csv`, `figures/fig17_*.csv` |

Figures 1 to 3 are schematics; Figures 14 and 15 show meshes and have no data file here.

## Terms

- **Grids.** L5, L4, L3, L2: NASA's nested ONERA M6 family (15 705, 121 841, 960 225 and 7 625 153 nodes), public at the
  Turbulence Modeling Resource, https://turbmodels.larc.nasa.gov. "Own" is the authors' mixed-element family (coarse, medium, fine).
- **NMG** nonlinear multigrid; **NK** Newton-Krylov; **SGS** symmetric Gauss-Seidel.
- **Eight-order stop** and **engineering stop**: Section 3.4 of the paper.
- `drop_*` columns: base-10 logarithm of a residual norm over its reference. Empty cells: not reached or not measured.
- The explicit scheme's histories keep every 20th row and the last one.
- `cp_experiment` in `figures/fig17_cp_at_taps.csv` is from V. Schmitt and F. Charpin, AGARD AR-138, 1979, as distributed by the resource above.
  The FUN3D and CFL3D columns of `tables/table11.csv` are published there too.

## License

The authors' data are under CC BY 4.0; see `LICENSE`, which also names the values taken from other sources. Please cite the paper when you use them.
