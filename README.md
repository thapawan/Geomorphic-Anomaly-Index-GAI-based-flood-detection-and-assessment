## Repository Structure

```text
gai-flood-robustness/
├─ README.md
├─ LICENSE
├─ CITATION.cff
├─ CONTRIBUTING.md
├─ CODE_OF_CONDUCT.md
├─ .gitignore
├─ requirements.txt
├─ environment.yml
├─ Makefile
├─ pyproject.toml
├─ setup.cfg
├─ src/
│  ├─ gai_flood/
│  │  ├─ __init__.py
│  │  ├─ alt_hypothesis.py           # AlternativeHypothesisTester
│  │  ├─ false_positives.py          # FalsePositiveAnalyzer
│  │  ├─ uncertainty.py              # UncertaintyQuantifier
│  │  ├─ flood_events.py             # AdditionalFloodTester
│  │  ├─ method_compare.py           # MethodComparer
│  │  ├─ transferability.py          # SpatialTransferabilityTester
│  │  ├─ utils.py                    # EE init, logging, sampling helpers
│  │  └─ config.py                   # Centralized parameters
│  └─ cli/
│     └─ run_assessment.py           # Entry-point CLI
├─ notebooks/
│  ├─ 01_quickstart.ipynb
│  ├─ 02_alt_hypotheses_demo.ipynb
│  ├─ 03_false_positive_workflow.ipynb
│  ├─ 04_uncertainty_and_sensitivity.ipynb
│  └─ 05_event_comparison_and_transfer.ipynb
├─ data/
│  ├─ external/
│  │  └─ FloodExtentFlorence.tif     # (placeholder path; not tracked)
│  ├─ interim/.gitkeep
│  └─ processed/.gitkeep
├─ configs/
│  ├─ default.yaml
│  └─ waccamaw_2018.yaml
├─ docs/
│  ├─ index.md
│  ├─ methodology.md
│  ├─ data_sources.md
│  ├─ uncertainty.md
│  ├─ results_templates.md
│  └─ figures/
└─ tests/
   ├─ test_alt_hypothesis.py
   ├─ test_uncertainty.py
   └─ test_utils.py
```

> **Note**: The `data/external` will contain your local path to the NC Flood raster. Use `.gitignore` to avoid committing large or restricted data.

***

## `README.md`

````markdown
# GAI Flood Robustness: A Comprehensive Validation Framework

**Status**: Research Code (Dissertation Chapter)  
**Author**: Pawan Thapa  
**Affiliation**: University of Alabama  
**Keywords**: Flood detection, Google Earth Engine, Geomorphic Anomaly Index (GAI), Validation, Uncertainty, Transferability

---

## ✨ Overview

This repository implements a **complete, robust validation framework** for the Geomorphic Anomaly Index (GAI)–based flood detection and assessment. It includes:

1. **Alternative Hypothesis Testing** — tests whether GAI detects non-flood changes (agriculture, urban development, seasonal vegetation, general wetness).
2. **False Positive Analysis** — characterizes and quantifies commission errors, with mitigation recommendations.
3. **Uncertainty Quantification** — Monte Carlo propagation and sensitivity analysis across pipeline components.
4. **Additional Flood Events** — evaluation on non-Florence events (e.g., 2019, 2022) and cross-event scaling.
5. **Method Comparison** — NDWI, SAR, HAND vs GAI; strengths/weaknesses and complementary use.
6. **Spatial Transferability** — across Waccamaw sections and to a nearby river (e.g., Black River).

The framework is designed to make the dissertation chapter **85–90% robustness-ready** with transparent assumptions, limitations, and reproducible scripts.

---

## 🧱 Features Map → Modules

- `src/gai_flood/alt_hypothesis.py` → `AlternativeHypothesisTester`
- `src/gai_flood/false_positives.py` → `FalsePositiveAnalyzer`
- `src/gai_flood/uncertainty.py` → `UncertaintyQuantifier`
- `src/gai_flood/flood_events.py` → `AdditionalFloodTester`
- `src/gai_flood/method_compare.py` → `MethodComparer`
- `src/gai_flood/transferability.py` → `SpatialTransferabilityTester`
- `src/gai_flood/utils.py` → Earth Engine init, sampling helpers, plotting
- `src/cli/run_assessment.py` → one-command execution for entire assessment

---

## 📦 Installation

### Option A: Conda (recommended)

```bash
git clone https://github.com/<your-username>/gai-flood-robustness.git
cd gai-flood-robustness
conda env create -f environment.yml
conda activate gai-flood
````

### Option B: pip

```bash
python -m venv .venv
source .venv/bin/activate   # (Windows: .venv\Scripts\activate)
pip install -r requirements.txt
```

***

## 🔐 Earth Engine & Authentication

This project uses **Google Earth Engine (GEE)** through the Python API.

1.  Create an account and install the API: <https://developers.google.com/earth-engine/guides/python_install>
2.  Authenticate once:

```python
import ee
ee.Authenticate()  # opens a browser for OAuth
ee.Initialize()
```

Or use `earthengine authenticate` in your shell (service accounts also supported).

> If running in Colab, use `ee.Authenticate()` + `ee.Initialize()` in the first cell.

***

## 🗂️ Data (Paths & Assumptions)

*   **GAI Target Image**: An Earth Engine `ee.Image` with band `GAI`.
*   **AOI**: An Earth Engine `ee.Geometry` (e.g., rectangle covering Waccamaw corridor).
*   **NC Flood Raster**: Local GeoTIFF for validation (Florence), e.g. `data/external/FloodExtentFlorence.tif`. *Not stored in repo*.

Update `configs/waccamaw_2018.yaml` with your AOI bounds, baseline years, thresholds, and local paths.

***

## 🚀 Quickstart

### 1) One-command full assessment

```bash
python -m src.cli.run_assessment \
  --config configs/waccamaw_2018.yaml \
  --nc-flood data/external/FloodExtentFlorence.tif
```

This will:

*   Run alternative hypotheses tests
*   Analyze false positives
*   Perform Monte Carlo & sensitivity
*   Evaluate additional flood events
*   Compare methods (NDWI, SAR, HAND)
*   Assess spatial transferability
*   Emit summary to console and save figures to `docs/figures/` and results as JSON to `data/processed/`.

### 2) Notebook demos

*   `notebooks/01_quickstart.ipynb` — GEE init + AOI + first test
*   `notebooks/02_alt_hypotheses_demo.ipynb` — run each hypothesis test
*   `notebooks/04_uncertainty_and_sensitivity.ipynb` — Monte Carlo & plots

***

## ⚙️ Configuration

`configs/default.yaml` (example):

```yaml
aoi:
  type: Rectangle
  coords: [-79.20, 33.85, -78.95, 34.15]

gai:
  band_name: "GAI"
  detection_threshold: 2.0

baseline:
  years: [2015, 2016, 2017]

sampling:
  scale: 100
  num_pixels: 1000
  seed: 42

outputs:
  figures_dir: "docs/figures"
  results_dir: "data/processed"
```

***

## 📈 Reproducible Outputs

*   Figures → `docs/figures/*`
*   JSON summaries → `data/processed/*.json`
*   Logs → `data/interim/run_*.log`

***

## ✅ Validation Components (What You’ll Get)

*   **Alternative Hypotheses**: clear accept/reject logic per scenario (agriculture, urban, vegetation seasonality, wetness).
*   **False Positives**: stratified by land cover (Dynamic World), with recommended mitigation (threshold tuning, proximity filters, temporal persistence, consensus).
*   **Uncertainty**: Monte Carlo (F1/area distributions, 95% CI) + parameter sensitivities (threshold, baseline years, embedding quality).
*   **Event Scaling**: correlation of discharge vs. GAI area across floods.
*   **Method Comparison**: NDWI and SAR baselines summarized with radar plots and bar charts.
*   **Transferability**: section-by-section and cross-river performance with clear “expected performance ranges.”

***

## 🧪 Testing

```bash
pytest -q
```

Includes smoke tests for EE init helpers and simple shape of Monte Carlo outputs.

***

## 🧰 Development

*   `pyproject.toml` + `setup.cfg` for linting/formatting:
    *   `ruff`, `black`, `isort`, `mypy` (optional)
*   `Makefile` helpers:

```Makefile
init:        ## install dev tools
format:      ## run black + isort
lint:        ## run ruff
test:        ## run pytest
docs:        ## build docs (mkdocs optional)
```

Run `make help` to list commands.

***

## 🔄 CI/CD (Optional)

Add `.github/workflows/ci.yml` to run lint+tests on PRs. Cache GEE auth if using service accounts. Save generated artifacts (plots/results) as CI artifacts for PR review.

***

## 🧭 Roadmap

*   [ ] Replace simulated placeholders with actual GEE outputs for NDVI/NDWI/SAR comparisons
*   [ ] Add HAND-based inundation layer for physics-based baseline
*   [ ] Introduce stratified sampling by distance-to-river (NHDPlus)
*   [ ] Add explainable AI layer (SHAP) for false positive classifier
*   [ ] Publish a Zenodo snapshot and add DOI in `CITATION.cff`

***

## 📚 Citation

If you use this framework, please cite:

```bibtex
@software{Thapa_GAI_Flood_Robustness_2026,
  author = {Thapa, Pawan},
  title = {GAI Flood Robustness: A Comprehensive Validation Framework},
  year = {2026},
  url = {https://github.com/<your-username>/gai-flood-robustness},
  version = {v1.0.0}
}
```

***

## 🔏 License

Choose one:

*   **MIT** (permissive; recommended for research code)
*   **Apache-2.0** (patent grant)
*   **GPL-3.0** (copyleft)

Default in this repo: **MIT** — see `LICENSE`.

***

## 🙌 Contributing

Contributions are welcome! See `CONTRIBUTING.md` for the process, coding standards, and how to add new events/methods. All interactions must follow the `CODE_OF_CONDUCT.md`.

***

## 🧩 Acknowledgments

*   Google Earth Engine for scalable geospatial processing.
*   Dynamic World land cover (Google/UNEP/WRI).
*   Sentinel-1/2 data providers and USGS for hydrologic data.

***

## 🔍 Notes & Limitations

*   Some metrics currently **simulate** results; wire them to your real GAI pipeline and flood catalog as you finalize. Be transparent in the dissertation chapter—this repo makes that easy by isolating simulated blocks behind clear function boundaries.
*   Ensure all third-party datasets are properly licensed and cited.

````

---

## `requirements.txt`

```txt
earthengine-api
geemap
numpy
pandas
matplotlib
seaborn
scipy
scikit-learn
rasterio
pyyaml
loguru
tqdm
````

## `environment.yml`

```yaml
name: gai-flood
channels: [conda-forge, defaults]
dependencies:
  - python=3.11
  - earthengine-api
  - geemap
  - numpy
  - pandas
  - matplotlib
  - seaborn
  - scipy
  - scikit-learn
  - rasterio
  - pyyaml
  - loguru
  - tqdm
  - ipykernel
  - jupyterlab
  - pip
  - pip:
      - ruff
      - black
      - isort
      - pytest
```

## `.gitignore`

```gitignore
# Python
__pycache__/
*.pyc
.venv/
.env

# Data
data/external/*
data/interim/*
data/processed/*
!data/**/.gitkeep

# Notebooks
.ipynb_checkpoints/

# OS / IDE
.DS_Store
.vscode/
.idea/

# Auth/keys
*.json
*.pem
ee_credentials/*
```

***

## `src/cli/run_assessment.py` (entry point)

```python
import argparse
import json
from pathlib import Path
import yaml
from loguru import logger
import ee

from gai_flood.alt_hypothesis import AlternativeHypothesisTester
from gai_flood.false_positives import FalsePositiveAnalyzer
from gai_flood.uncertainty import UncertaintyQuantifier
from gai_flood.flood_events import AdditionalFloodTester
from gai_flood.method_compare import MethodComparer
from gai_flood.transferability import SpatialTransferabilityTester
from gai_flood.utils import init_ee, parse_aoi_rect

def main():
    parser = argparse.ArgumentParser(description="Run complete GAI flood robustness assessment.")
    parser.add_argument("--config", required=True, help="YAML config path")
    parser.add_argument("--nc-flood", required=True, help="NC flood raster path")
    args = parser.parse_args()

    with open(args.config, "r") as f:
        cfg = yaml.safe_load(f)

    init_ee()

    aoi = parse_aoi_rect(cfg["aoi"]["coords"])
    gai_target = ee.Image.constant(0).rename(cfg["gai"]["band_name"]).clip(aoi)  # replace with your GAI

    results_dir = Path(cfg["outputs"]["results_dir"])
    results_dir.mkdir(parents=True, exist_ok=True)

    # 1. Alternative hypotheses
    hyp = AlternativeHypothesisTester(gai_target, aoi)
    alt_results = hyp.run_all_tests()

    # 2. False positives
    fp = FalsePositiveAnalyzer(gai_target, args.nc_flood, aoi, threshold=cfg["gai"]["detection_threshold"])
    fp_char = fp.characterize_false_positives()
    fp_rates = fp.quantify_fp_errors()
    fp_recs = fp.recommend_fp_mitigation()

    # 3. Uncertainty
    uq = UncertaintyQuantifier({})
    mc = uq.monte_carlo_uncertainty(n_simulations=50)
    sens = uq.sensitivity_analysis()

    # 4. Flood events
    fe = AdditionalFloodTester(aoi)
    r2019 = fe.test_2019_flood()
    r2022 = fe.test_2022_flood()
    cmp = fe.compare_multiple_events()

    # 5. Methods
    mcpr = MethodComparer(aoi)
    ndwi = mcpr.compare_ndwi_method()
    sar = mcpr.compare_sar_method()
    comp = mcpr.create_comparison_summary()

    # 6. Transferability
    tr = SpatialTransferabilityTester(aoi)
    sections = tr.test_different_waccamaw_sections()
    other = tr.test_different_river()
    framework = tr.create_transferability_framework()

    results = {
        "alternative_hypotheses": alt_results,
        "false_positives": {"characteristics": fp_char, "rates": fp_rates, "recommendations": fp_recs},
        "uncertainty": {"monte_carlo": mc, "sensitivity": sens},
        "additional_floods": {"2019": r2019, "2022": r2022, "comparison": cmp},
        "method_comparison": {"ndwi": ndwi, "sar": sar, "comprehensive": comp},
        "transferability": {"sections": sections, "different_river": other, "framework": framework},
    }

    out = results_dir / "complete_assessment.json"
    out.write_text(json.dumps(results, indent=2))
    logger.info(f"Saved results to {out}")

if __name__ == "__main__":
    main()
```

***

## `src/gai_flood/utils.py`

```python
from loguru import logger
import ee

def init_ee():
    try:
        ee.Initialize()
        logger.info("Earth Engine initialized.")
    except Exception:
        ee.Authenticate()
        ee.Initialize()
        logger.info("Earth Engine authenticated and initialized.")

def parse_aoi_rect(coords):
    # coords: [xmin, ymin, xmax, ymax]
    return ee.Geometry.Rectangle(coords)
```

***

## `CITATION.cff`

```yaml
cff-version: 1.2.0
title: "GAI Flood Robustness: A Comprehensive Validation Framework"
message: "If you use this software, please cite it as below."
type: software
authors:
  - family-names: Thapa
    given-names: Pawan
version: "1.0.0"
date-released: 2026-03-11
repository-code: "https://github.com/<your-username>/gai-flood-robustness"
```

***

## `CONTRIBUTING.md` (excerpt)

```markdown
# Contributing

1. Fork the repo; create feature branches from `main`.
2. `conda env create -f environment.yml && conda activate gai-flood`
3. Run `ruff`, `black`, `pytest` locally before PR.
4. Add tests for new modules. Document config parameters.
5. Avoid committing data. Place sample configs in `configs/`.

Thank you for helping improve the robustness framework!
```

***

## `LICENSE` (MIT)

```text
MIT License
...
```

***
