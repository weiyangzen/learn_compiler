# Research: sources/binutils-gdb/sim/bfin/dv-bfin_evt.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_evt.c`
Implements the 16-entry core event vector table as a simple MMR-backed `evt[]` array, plus helper APIs used by the core exception controller: `cec_set_evt()`, `cec_get_evt()`, and `cec_get_reset_evt()`. Integration is direct with `dv-bfin_cec.h` and cached CPU device state via `DV_STATE_CACHED`. Risks are minimal but visible: `cec_get_reset_evt()` is hardcoded to `0xef000000` with an `XXX`, and the raw MMR access path assumes the mapped block is correct rather than range-checking indices.
