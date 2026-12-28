# Unsaturated-soil-numerical-modeling
## Caveats & Scope
- **Standalone / Consolidated script**: The current file contains multiple experimental revisions; before public release, extract only the final script and remove the Colab Drive URL.
- **Reference-guided sampling**: `sample_stratified_indices` uses the FDM reference gradient (`h_ref`) to select guide points, so this is not a purely unsupervised PINN benchmark.
- **Numerical guards**: `nan_to_num`, clamping, PDE loss scaling/capping, and `Fs` clipping (`[0.05, 10.0]`) are used for stability rather than exact physical bounds.
- **Simplified mechanics**: `mechanics_from_h` is a synthetic error-propagation proxy (minimum thickness, surcharge, and pore-pressure penalty) and is not intended for site-specific slope design.
- **Outputs & cache**: Running the script writes CSV/PNG files to the working directory and reuses `_FDM_CACHE` in memory.
