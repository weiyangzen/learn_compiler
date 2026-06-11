# Research: sources/binutils-gdb/sim/common/cgen-fpu.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-fpu.c`
- Purpose: tiny helper layer for CGEN FP support.
- Important symbols/config: `cgen_sf_snan_p`, `cgen_df_snan_p`, and no-op error handler `cgen_fpu_ignore_errors`.
- Dependencies/integration: wraps `sim_fpu_is_nan`; provides a default callback for owners not interested in FP exceptions.
- Risks: `snan` helpers only test generic NaN status, not signaling-vs-quiet distinctions.
- Study notes: this file is intentionally minimal because most behavior lives in the ops vtable implementation.
