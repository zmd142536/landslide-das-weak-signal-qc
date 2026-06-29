# Stable-background-constrained weak-signal protection and selective noise suppression for landslide and rockfall DAS monitoring

This repository contains the reproducible code for the manuscript:

**Stable-background-constrained weak-signal protection and selective noise suppression for landslide and rockfall DAS monitoring**

The framework builds a stable-background library from DAS records, extracts candidate
events from monitoring data, scores event-level monitoring value and artifact evidence,
applies conservative event routing, and selectively repairs low-risk artifacts.

## Repository contents

- `src/`: core method and reusable processing scripts.
- `scripts/`: numbered reproduction scripts copied from the working implementation.
- `configs/`: parameter notes and suggested run order.
- `data_manifest/`: Brienz raw-file list and Zenodo file manifest.
- `docs/`: reproduction workflow, data dictionary, and availability statements.

## Recommended run order

```bash
conda env create -f environment.yml
conda activate landslide-das-weak-signal-qc

python scripts/03_generate_synthetic_geohazard_das.py
python scripts/04_validate_synthetic_with_method.py
python scripts/10_run_traditional_baselines.py
python scripts/11_run_unsupervised_event_baselines.py
python scripts/12_evaluate_waveform_denoising.py
python scripts/13_plot_fig4_fig5.py
python scripts/14_plot_fig2_fig3.py
python scripts/07_run_ablation_and_plot.py
python scripts/18_run_brienz_high_level_validation.py
python scripts/19_plot_brienz_high_level_figures.py
python scripts/20_plot_brienz_case_diagnostics.py
```

The scripts currently contain hard-coded local paths used in the manuscript analysis.
Before running on another machine, update these paths or replace them with the
corresponding paths in the Zenodo package.

## Data

Derived figure-source data, supplementary tables, and Brienz validation results are
included in the Zenodo deposit package. The original Brienz DAS H5 files are not
redistributed here; use the original Brienz data repository and the file list in
`data_manifest/brienz_raw_h5_file_list.csv`.

## Citation

Please cite the manuscript and the Zenodo DOI once available.
