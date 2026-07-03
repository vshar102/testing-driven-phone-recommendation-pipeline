# Testing-Driven Data Science Pipeline (pytest/ipytest)

`testing-driven-phone-recommendation-pipeline`  ·  Portfolio project  ·  MIT License

## Overview

A data-analysis pipeline recommending a mobile phone for enterprise procurement, built with unit tests embedded directly in the workflow using `pytest`/`ipytest` — demonstrating a testing discipline that is unusual inside notebook-based data science work.

## Problem Statement

Notebook-based data science pipelines are rarely tested, which makes silent data-quality regressions easy to miss. This project shows a lightweight pattern for unit-testing data-transformation functions inside a notebook workflow using `ipytest`.

## Approach

Wraps core data-cleaning/aggregation functions in testable units and runs `pytest`-style assertions inline via `ipytest`, so the pipeline fails loudly if a transformation's output no longer matches expectations.

## Tech Stack

Python, pandas, pytest, ipytest

## Results

All embedded tests pass against the current dataset; see the notebook's test cells for the specific assertions checked (e.g. expected row counts, non-null constraints, aggregation correctness).

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install pandas pytest ipytest matplotlib seaborn jupyter
```

## Usage

```bash
jupyter notebook notebook.ipynb
```
The notebook's test cells can also be extracted into a standalone `test_pipeline.py` and run with `pytest` from the command line.

## Project Structure

```
.
├── notebook.ipynb
└── README.md
```

## Security Considerations

No API keys or credentials are committed to this repository. Where the project
calls an external API, copy `.env.example` to `.env` and supply your own key —
`.env` is git-ignored.

## Troubleshooting

- If a notebook cell fails on a missing package, install the pinned versions
  in `requirements.txt` (or the imports listed in Tech Stack above) rather than
  the latest release, since some ML libraries change APIs between minor versions.
- Large datasets and model checkpoints are intentionally excluded from this
  repository (see `.gitignore`) to keep it lightweight — see Setup for how to
  obtain or regenerate them.

## Roadmap

- [ ] Extract the tested functions into a standalone module + `test_pipeline.py` runnable outside the notebook
- [ ] Add CI that runs the extracted test suite on every push
- [ ] Add data-schema validation (e.g. pandera) ahead of the tests

## License

Licensed under the MIT License — see `LICENSE`.

---
*This project originated as a guided DataCamp practical exercise and was
independently re-packaged, documented, and prepared for portfolio presentation.
The premise/business framing in the notebook is illustrative, not a real client engagement.*
