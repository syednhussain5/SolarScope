# SolarScope
### Mining 60 Years of Space Weather, from Archive to Live Feed

A data mining package that combines **published big data** with a **real-time stream** from the same domain.

| | Data set | Source | Size |
|---|---|---|---|
| Big data (publication) | OMNI2 hourly solar wind + geomagnetic indices, 1963 → now | NASA SPDF. King & Papitashvili (2005), *JGR* 110, A02104 | 560,718 rows × 55 variables (31 M cells), 184 MB raw |
| Real-time | 1-min solar wind (V, N, T, Bt, Bz), Kyoto Dst, planetary Kp, alert bulletins | NOAA SWPC JSON API | updates every minute |

**Algorithm: the Matrix Profile** (Yeh, Keogh et al., ICDM 2016, via `stumpy`). It is used for discord (anomaly) discovery,
motif-set mining of storm archetypes, and MASS-based analog forecasting of the live data against 60 years of history.

## Files
| File | What it is |
|---|---|
| `SpaceWeather_DataMining.ipynb` | The full project, **already executed with real data** (outputs included) |
| `SpaceWeather_DataMining.html` | The same notebook as a static report (opens in any browser, good for submission) |
| `figures/` | 14 figures (V1–V13) as PNG |
| `data/raw/omni2/` | 64 yearly OMNI2 files from NASA, downloaded automatically on the first run (not stored in the repo) |
| `data/raw/swpc/` | Latest NOAA real-time snapshot (updated on every live run) |
| `requirements.txt` | Python packages |

## How the project requirements map to the notebook
| Requirement | Section |
|---|---|
| Load data, show retrieval | §1 (HTTP GET, headers, raw lines, parallel download + cache, Parquet) and §2 (5 live JSON endpoints, upsert into DuckDB, polling) |
| Query the data | §3: 7 SQL queries in DuckDB (coverage, top storms, yearly stats, partition pruning with `EXPLAIN`, live tables, live-vs-history percentiles) plus storm detection with SQL window functions in §4 |
| Uncommon algorithm | §6: Matrix Profile (discords, motif sets) and §7: MASS analog forecasting with a backtest against persistence |
| Transform the data | §4: gap repair, physics features (V·Bs, Newell coupling), storm event extraction, superposed-epoch matrices, 27-day Bartels reshaping |
| Visualise in different ways | V1–V13: heatmaps, stacked bars, log-log CCDF, scatter, epoch bands, recurrence matrix, matrix-profile trace, motif gallery, live dashboard, percentile bars, forecast fan, RMSE curves |
| Insights | §8: 12 findings computed from the run, plus a discussion |

## Run it yourself
```bash
pip install -r requirements.txt
jupyter notebook SpaceWeather_DataMining.ipynb      # then Run All (~1–2 min)
```
With internet, the notebook fetches the **live** NOAA feeds and refreshes the current year of OMNI2. Offline, it falls back to the cached
files in `data/`. Set `POLL_ROUNDS > 1` in the config cell to keep streaming live data into `data/spaceweather.duckdb`.

*Note on the included run:* it was executed on 19 Dec 2026 at ~05:30 UTC. The NOAA snapshot was fetched at 05:25 UTC, and the
notebook replayed it (its output says `OFFLINE -> snapshot`) because the execution sandbox had no direct access to NOAA.
Running it on your own machine shows `HTTP 200` and fresh live data.
