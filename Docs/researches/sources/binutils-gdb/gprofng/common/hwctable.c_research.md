# Research: sources/binutils-gdb/gprofng/common/hwctable.c

Source group: `group-000457-3ce2a02061c7`
Grouped report: `Docs/researches/groups/group-000457-3ce2a02061c7_research.md`

## `sources/binutils-gdb/gprofng/common/hwctable.c`
Purpose: central hardware-counter catalog and lookup layer for gprofng. It defines per-CPU `Hwcentry` tables, discovers backend-supported raw events, derives user-visible aliases/default counter sets, validates requested counter expressions, and formats help/usage output for `collect` and `er_kernel`.

Important symbols/configuration:
- `PRELOAD*`, `PRELOAD()`, `PRELOAD_DEF`, `PRELOAD_DEF_ERKERNEL`: hard-coded sampling interval policy, with `timecvt` distinguishing event counts, CPU-cycle conversion, and reference-cycle conversion.
- Large static `Hwcentry` tables (`intel*List`, `amd_*`, `generic_list`, `papi_generic_list`) plus `cputabs[]`: architecture/model-specific alias definitions and default counter expressions.
- `cpu_list_t`, `cpcx_*` globals: process-wide cached state for detected CPU, supported attributes, raw/std/hidden lists, default counters, precise-event availability, and max concurrent counters.
- `ptr_list` helpers and `hwc_process_raw_ctrs()`: build dynamic lists from backend callbacks and merge static table metadata into discovered raw counters.
- Public entry points: `hwc_lookup()`, `hwc_validate_ctrs()`, `hwc_post_lookup()`, `hwc_get_default_cntrs2()`, `hwc_usage*()`, `hwc_get_*()`.

Dependencies/integration:
- Uses Linux `perf_event` constants plus `hwcdrv.h` backend APIs such as `get_hwcdrv()`, `hwcdrv_get_descriptions()`, `hwcfuncs_bind_hwcentry()`, `read_cpuinfo()`, and counter-string parsers.
- Includes arch-specific tables from headers like `hwc_amd_zen3.h`, `hwc_amd_zen4.h`, `hwc_intel_icelake.h`, and ARM-specific files when applicable.
- Sits between low-level backend discovery and user-facing tooling: it translates backend event names into stable aliases, default presets, and formatted help text.

Risks/quirks visible in the code:
- State is global and mutable (`initialized`, `cpcx_*`, `metricbuf`), so the module is not obviously thread-safe.
- Several comments flag leaks or ownership issues: numeric-counter fallback in `process_ctr_def()` (`// Leaks?`), `hwc_post_lookup()` metric replacement (`// leaks`), and extensive shallow-copy patterns.
- `ptrarray_find()` takes `check_regno`/`regno` but ignores them in the visible implementation, so name matches can succeed without actual register filtering.
- `ptr_list_add()` silently drops additions on `realloc` failure, which can degrade capability discovery without surfacing an error.
- Behavior is highly table-driven and CPU-ID-specific; correctness depends on hard-coded model mappings, event aliases, and errata workarounds remaining current.

Study notes:
- Alias classes are encoded structurally: visible alias = `name` + `int_name` + `metric`; hidden alias = `name` + `int_name` + no `metric`; internal/raw template = `name` only.
- Memoryspace/backtracking support is controlled by `memop`, `+`/`-` prefixes, CPU family checks, and backend support bits.
- Default counter expressions must use the documented double-comma format in `cputabs[]`, because parsing expects alternating `counter,value` tokens.
