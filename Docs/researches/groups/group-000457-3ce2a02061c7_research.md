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

## `sources/binutils-gdb/gprofng/common/lib-config.h.in`
Purpose: `autoheader` template for the common library’s generated configuration header. It provides the compile-time portability macros that `configure` will resolve into `lib-config.h`.

Important symbols/configuration:
- Header/feature probes: `HAVE_DLFCN_H`, `HAVE_STDINT_H`, `HAVE_UNISTD_H`, etc.
- Package metadata: `PACKAGE`, `PACKAGE_VERSION`, `PACKAGE_STRING`, `PACKAGE_BUGREPORT`, `VERSION`.
- Feature-test toggles: `_ALL_SOURCE`, `_GNU_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`, `__EXTENSIONS__`, `_POSIX_SOURCE`, `_POSIX_1_SOURCE`, `_MINIX`.
- `LT_OBJDIR`: libtool staging directory macro.

Dependencies/integration:
- Generated from `configure.ac` by `autoheader`; downstream C sources are expected to include the configured output, not this template directly.
- Establishes the portability contract for the `gprofng/common` codebase by controlling header inclusion and libc/platform extension visibility.

Risks/study notes:
- This file is declarative only; any mismatch between `configure.ac` checks and code expectations becomes a build-time portability failure.
- Feature-test macros matter only if the generated header is included early enough in translation units.
- Because everything is `#undef`, a stale or missing configure step would leave consumers without required platform definitions.

## `sources/binutils-gdb/gprofng/common/opteron_pcbe.c`
Purpose: AMD x86 performance-counter backend definition for older Opteron/Athlon64 and Family 10h processors, with PAPI-style generic aliases and event-number translation.

Important symbols/configuration:
- Data models: `amd_event_t` for raw event definitions (`name`, event code, valid umask bits) and `amd_generic_event_t` for generic-name-to-raw-name mappings.
- Macro-built tables: `AMD_cmn_events`, `OPT_events`, `AMD_FAMILY_10h_cmn_events`, plus matching generic alias tables.
- `opt_pcbe_init()`: selects the active event tables and documentation string from CPUID vendor/family/model.
- `opt_pcbe_get_events()`: enumerates all visible events for each of four counters and also forwards any `raw_hwc_tbl` entries that use perf-event typed definitions.
- `opt_pcbe_get_eventnum()`: maps a raw or generic event name to hardware selector bits and allowed user-umask mask.
- `hdrv_pcbe_opteron_api`: exported backend vtable.

Dependencies/integration:
- Depends on `hwcdrv.h` for CPUID helpers, `Hwcentry`, callback types, and eventsel macros like `EXTENDED_EVNUM_2_EVSEL` and `PERFCTR_UMASK_SHIFT`.
- Feeds the broader hardware-counter driver layer with AMD-specific event discovery and encoding logic.

Risks/quirks visible in the code:
- Zen3/Zen4 handling in `opt_pcbe_init()` sets only `amd_impl_name`; it does not populate `amd_events` or `amd_generic_events`, so newer-family support here appears name-only.
- `opt_pcbe_get_eventnum()` treats the “no tables” case as success with `*eventsel = 0`, implying special handling elsewhere; on its own, that is easy to misuse.
- Coverage is explicitly family-limited and table-driven; new AMD families require manual updates to event tables and generic mappings.
- Generic aliases intentionally disable user umask extension by returning `event_valid_umask = 0`.

Study notes:
- `opt_pcbe_ncounters()` hard-codes four PMCs.
- `raw_hwc_tbl` bridging means perf-event-based raw definitions can supplement or bypass the legacy AMD tables, which is likely how newer paths integrate.

## `sources/binutils-gdb/gprofng/config/bison.m4`
Purpose: local Autoconf macro set for locating a sufficiently new GNU Bison and for establishing safer `YACC`/`YFLAGS` defaults than stock `AC_PROG_YACC`.

Important symbols/configuration:
- `gl_PROG_BISON([VARIABLE], [MIN_BISON_VERSION])`: finds `bison`, checks version via `%require` in a temporary grammar plus `--version` parsing, and substitutes `VARIABLE` with `bison` or `:`.
- `gl_BISON`: sets default `YACC='bison -o y.tab.c'` and declares `YACC`/`YFLAGS` as configurable environment variables with custom help text.
- Comments document two intended integration styles: direct Bison invocation for Bison-extension grammars, or optional `YFLAGS` honoring via `gl_BISON`.

Dependencies/integration:
- Consumed from `configure.ac` and `Makefile.am`; it is build-system infrastructure, not runtime code.
- Explicitly works around known Autoconf `AC_PROG_YACC` issues for newer toolchains.

Risks/study notes:
- Version parsing relies on the `GNU Bison` banner format and could mis-detect nonstandard outputs.
- On failure, the selected variable becomes `:`, so later build logic must treat that as “tool unavailable” rather than a usable compiler.
- The compile test uses a tiny generated grammar with `%require`, so the real compatibility gate is Bison’s parser-skeleton feature support, not just binary presence.
