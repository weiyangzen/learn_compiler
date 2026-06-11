# Research: sources/binutils-gdb/gprofng/common/hwcentry.h

Source group: `group-000456-1aa00e272930`
Grouped report: `Docs/researches/groups/group-000456-1aa00e272930_research.md`

## `sources/binutils-gdb/gprofng/common/hwcentry.h`
- Purpose: defines `Hwcentry`, the core counter-description/configuration struct, plus backtracking/memory-profile semantics and HWC lookup/query APIs.
- Important symbols/config:
  - `ABST_type` encodes backtracking capability and special sampling modes (`ABST_LOAD`, `ABST_STORE`, `ABST_EXACT`, `ABST_EXACT_PEBS_PLUS1`, etc.).
  - `Hwcentry` fields above the marked line are table-layout sensitive; below it are more flexible runtime/config fields including perf-event-specific `use_perf_event_type`, `type`, `config`, `config1`, and adaptive-overflow controls `min_time`, `min_time_default`, `ref_val`.
  - Convenience macros: `HWCTIME_*`, `HWC_VAL_*`, `HWCENTRY_USES_SAMPLING`.
- Dependencies: includes `hwc_cpus.h` for CPU/register constants and `gp-time.h` for `hrtime_t`; includes `<stdio.h>` only outside libcollector.
- Integration role: this is the central schema passed through parsing (`hwc_lookup`), validation, driver binding, UI/help text, and post-processing. `hwcdrv.c` directly consumes `Hwcentry` fields to build `perf_event_attr`.
- Risks:
  - Field-order comment indicates some tables depend on exact struct prefix layout.
  - Many APIs return partially owned data: some strings are heap-owned, some static; misuse can leak or double-free.
  - `volatile int val` and legacy temporary fields `lval/hval` hint at historical coupling and possible semantics drift.
- Study notes: the most relevant fields for Linux perf are `int_name`, `reg_num`, `val`, `memop`, and the perf-event override fields. The rest of the declarations document the broader HWC selection pipeline.
