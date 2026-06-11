# Research: sources/bpf-next/drivers/media/tuners/tda18271-maps.c

Source group: `group-002241-0395c63f27cb`
Grouped report: `Docs/researches/groups/group-002241-0395c63f27cb_research.md`

## `sources/bpf-next/drivers/media/tuners/tda18271-maps.c`
Purpose: data tables and lookup helpers that parameterize the TDA18271 driver by revision, frequency range, and broadcast standard. Important symbols: large static tables for main/cal PLL divisors, BP filter, KMCO, RF band, gain taper, RF calibration, IR measurement, thermometer conversion, CID targets, RF tracking filter templates, and default per-standard IF/AGC maps; `tda18271_lookup_pll_map()` and `tda18271_lookup_map()` convert frequencies to register values; `tda18271_assign_map_layout()` selects c1 vs c2 map layouts and seeds RF calibration state. Dependencies/integration: consumed by both common and FE code; `priv->maps`, `priv->std`, and `priv->rf_cal_state` are initialized here. Risks: the driver’s tuning/calibration correctness depends almost entirely on these tables; out-of-range lookups return errors, but many callers proceed optimistically. Study notes: for behavior questions, start here before reading the control flow; most “magic” values in other files come from these maps.
