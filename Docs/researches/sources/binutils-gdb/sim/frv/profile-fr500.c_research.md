# Research: sources/binutils-gdb/sim/frv/profile-fr500.c

Source group: `group-000613-1f437af9bb5d`
Grouped report: `Docs/researches/groups/group-000613-1f437af9bb5d_research.md`

## `sources/binutils-gdb/sim/frv/profile-fr500.c`
- Purpose: main FR500 family profiling/timing engine, also reused by the fictional `frv`, `simple`, and `tomcat` machine variants.
- Important symbols/config: `fr500_model_insn_before/after` manage rolling bitsets in `MODEL_FR500_DATA`; helper flags distinguish prior FR use as floating-point op vs media op vs complex CCR producer (`cur_fpop`, `cur_media`, `cur_cc_complex`). Exported handlers cover integer, load/store, floating-point, media, cache-control, barriers, and commit/clear instructions.
- Core modeling pattern: pass 1 waits on architectural/resource hazards (`vliw_wait_for_*`, `load_wait_for_*`, `handle_resource_wait`) and sometimes temporarily decreases busy counts to encode special short-latency reuse rules; pass 2 computes result availability using `update_*_latency`, `update_*_ptime`, cache requests, and resource latencies for divide/sqrt/media units.
- Dependencies/integration: deeply tied to `FRV_PROFILE_STATE`, `CPU_VLIW`, instruction attributes from `IDESC`/`CGEN_ATTR_VALUE`, cache objects (`CPU_INSN_CACHE`, `CPU_DATA_CACHE`), special registers such as `GNER`/`FNER`, and a large simulator helper surface for resource accounting.
- Integration role: this is the baseline timing model that other FR4xx/FR55x files inherit from or adapt; it also bridges instruction execution with cache maintenance side effects through `request_cache_invalidate/flush/preload/unlock`.
- Risks: very large hand-coded model with repeated hazard logic and architecture-table comments; subtle restore/adjust symmetry bugs would be hard to spot. Some behavior is intentionally encoded through magic constants (e.g. `+19`, `+3`, resource delays) with little local abstraction.
- Study notes: read in layers: lifecycle/reset helpers first, then a simple unit like `u_integer`, then one complex two-pass unit (`u_idiv` or `u_float_arith`), then media/cache-control families. The file effectively documents the simulator’s internal timing DSL.
