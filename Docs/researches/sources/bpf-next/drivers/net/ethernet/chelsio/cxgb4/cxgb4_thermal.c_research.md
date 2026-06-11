# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_thermal.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_thermal.c`
- Purpose: exposes adapter temperature through the Linux thermal framework.
- Important symbols: `cxgb4_thermal_get_temp()` queries firmware param `FW_PARAM_DEV_DIAG_TMP`; `trip` is a single global `THERMAL_TRIP_CRITICAL`; `cxgb4_thermal_init()` queries `FW_PARAM_DEV_DIAG_MAXTMPTHRESH`, registers a thermal zone, and enables it; `cxgb4_thermal_remove()` unregisters.
- Dependencies: thermal core APIs, firmware parameter query `t4_query_params()`, adapter `ch_thermal` state from `cxgb4.h`.
- Integration role: lightweight monitoring hook driven entirely by firmware-reported diagnostics.
- Risks: returns `-1` instead of a normal errno on read failure; `trip` is a file-scope static object mutated at init time, so multi-adapter behavior depends on how thermal core copies trip data; only one critical trip is modeled.
- Study notes: this code is firmware-parameter glue, not a complex sensor driver.
