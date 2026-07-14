# vc-status-rankings

A network-based indicator of venture capital fund status, built from Crunchbase syndication data.

<!-- TODO: expand -->

## Overview

This project constructs a directional influence measure for VC funds by treating co-investment syndicates as a directed graph of lead → follower relationships, then ranking funds with two complementary PageRank variants. Rankings are computed within strata (investment stage × region) and over rolling time windows, so that a fund's position reflects how it is treated by its peers in a comparable segment of the market at a given moment.

<!-- TODO: expand -->

## Motivation

Public discussion of venture capital relies on two very different kinds of rankings, and both have well-known limits.

Journalistic and industry lists (Midas, Forbes, various trade publications) are timely and widely read, but their methodology is largely opaque, they mix incompatible criteria, and they tend to reward funds that are already famous. Academic rankings, by contrast, are typically built on realized returns (IRR, TVPI, DPI) or on eventual exit outcomes. These are rigorous but arrive years after the fact, cover only a fraction of the universe, and say little about the current standing of a fund among its peers.

This project asks whether a middle path is possible: an indicator that is (i) reproducible and transparent, (ii) available in near real time from observable co-investment behavior, and (iii) grounded in a clear structural interpretation — a fund is "high-status" to the extent that other high-status funds choose to follow it into deals.

<!-- TODO: expand -->

## Methodology

The core object is a directed graph built from co-investment rounds in Crunchbase. For each financing round with an identifiable lead investor, an edge is drawn from every follower to the lead. Edge weights account for round size, number of co-investors, and recency.

Two PageRank variants are computed on this graph:

1. A **standing** PageRank on the lead → follower graph, capturing how often a fund is chosen as a lead by other well-connected funds.
2. A **selectivity** PageRank on the reversed graph, capturing how discriminating a fund is in the leads it follows.

Rankings are computed separately within each stratum defined by investment **stage** (seed, early, growth) and **region**, so that a seed fund in Europe is not compared against a US growth fund. Everything is recomputed on **rolling windows** (currently 3-year, sliding annually) to track how a fund's position evolves and to test the stability of the ordering.

<!-- TODO: expand — describe edge-weight formula, damping factor, stratification cutoffs, and validation against exit outcomes -->

## Repository structure

```
vc-status-rankings/
├── notebooks/          Jupyter / Colab notebooks (exploration → results)
│   ├── 01_setup_and_explore.ipynb
│   ├── 02_graphs_and_ranks.ipynb
│   └── 03_sensitivity_and_validation.ipynb
├── src/                Reusable Python modules
├── results/            Generated tables, figures, ranking snapshots
├── docs/               Written methodology and notes
│   └── methodology.md
├── data/               Raw and derived data (gitignored — Crunchbase is licensed)
├── requirements.txt
├── LICENSE
└── README.md
```

## How to reproduce

```bash
git clone https://github.com/<your-username>/vc-status-rankings.git
cd vc-status-rankings
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Place the Crunchbase extract under `data/` (not tracked). Then run the notebooks in order:

1. `notebooks/01_setup_and_explore.ipynb` — load the extract, sanity-check coverage.
2. `notebooks/02_graphs_and_ranks.ipynb` — build the graphs, compute both PageRanks per stratum and window.
3. `notebooks/03_sensitivity_and_validation.ipynb` — robustness checks and comparison against exit-based benchmarks.

Notebooks are designed to run in Google Colab as well as locally.

<!-- TODO: expand — pin data schema, exact Crunchbase snapshot date, expected runtime -->

## Status

Work in progress — Master's thesis at **IREN, Université Paris-Dauphine – PSL**. Defense expected September 2026.

This repository is a live working copy: results, methodology, and code are still evolving. Numbers should not be cited until the thesis is defended.
