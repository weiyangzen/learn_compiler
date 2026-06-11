## `sources/binutils-gdb/gprofng/common/gp-experiment.h`
- Purpose: central constants header for gprofng experiment format, file/layout names, XML/log token strings, and collector-related environment variable names.
- Important symbols/config: `SUNPERF_VERNUM`/`SUNPERF_VERNUM_MINOR`/`SUNPERF_VERNUM_LEAST` gate on-disk format compatibility; `DESCENDANT_EXPT_KEY` plus `IS_DESC_EXPT`/`IS_FNDR_EXPT` distinguish descendant vs founder experiments; many `SP_*` macros define canonical filenames and XML/log record names.
- Dependencies: includes `Emsgnum.h` for collector/log message category symbols; `IS_DESC_EXPT` uses `strstr`, so users must have string declarations in scope elsewhere.
- Integration role: shared vocabulary between collector, analyzer, and experiment readers/writers; any code emitting files like `log.xml`, `map.xml`, `warnings.xml`, or log command names such as `SP_JCMD_SAMPLE` must match these literals.
- Risks: values are ABI/data-format sensitive; changing version numbers, filenames, or `SP_JCMD_*` tokens can break backward compatibility or post-processing. The descendant-experiment test is substring-based and may misclassify unusual paths.
- Study notes: treat this as a schema/constants file for experiment persistence rather than behavior; review together with code that writes experiment directories and parses log/XML records.

## `sources/binutils-gdb/gprofng/common/gp-time.h`
- Purpose: small portability layer for high-resolution time types and APIs.
- Important symbols/config: `hrtime_t` is `long long`; `timestruc_t` aliases `struct timespec`; `ITIMER_REALPROF` is mapped to `ITIMER_PROF`; `NANOSEC` and `MICROSEC` provide unit constants; exported APIs are `gethrtime()` and `gethrvtime()`.
- Dependencies: pulls in `<sys/time.h>` and relies on `struct timespec` being available from system headers.
- Integration role: shared timing abstraction used by hardware-counter code and likely broader collector/profiler logic for timestamps and overflow pacing.
- Risks: the header declares but does not define `gethrtime`/`gethrvtime`; correctness depends on platform-specific implementations. `hrtime_t` width/sign assumptions are baked into arithmetic elsewhere.
- Study notes: important mainly because `Hwcentry.min_time` and overflow timestamps in HWC code are expressed in this type.

## `sources/binutils-gdb/gprofng/common/hwc_cpus.h`
- Purpose: CPU-identification catalog for hardware-counter support, including CPU info structure, counter-register helpers, and numeric CPU version IDs.
- Important symbols/config: `cpu_info_t`; `read_cpuinfo()`; `MAX_PICS` hard-limits simultaneous counters to 20; `regno_t`, `REGNO_ANY`, `REGNO_INVALID`, and `REG_LIST_*` helpers; large block of `CPC_*` CPU IDs for SPARC, Intel, AMD, Fujitsu, Arm; AMD/Arm/RISC-V vendor/model enums; `LIBCPC2_CPU_LOOKUP_LIST` maps CPU description strings to stable IDs.
- Dependencies: standalone header, but intended for use by HWC discovery/binding code. Comments explicitly say changing numeric IDs can make older experiments unreadable.
- Integration role: stable compatibility layer between CPU detection, event tables, and experiment replay/post-processing. `hwcdrv_lookup_cpuver()` in `hwcdrv.c` consumes `LIBCPC2_CPU_LOOKUP_LIST`.
- Risks: string-prefix lookup against `LIBCPC2_CPU_LOOKUP_LIST` is fragile if implementation names drift. The header mixes architecture families and vendor enums in one namespace, so consumers must know which constants are comparable. `char *` fields in `cpu_info_t` imply ownership/lifetime questions not described here.
- Study notes: this file is effectively part of the experiment ABI because `cpcN_cpuver` values persist across collection and analysis.

## `sources/binutils-gdb/gprofng/common/hwcdrv.c`
- Purpose: Linux perf-event hardware-counter driver implementation backing gprofng’s HWC overflow profiling.
- Important symbols/config:
  - CPU-specific plug-in model via `hdrv_pcbe_api_t`, `pcbe_driver`, and included implementation files `cpuid.c`, `opteron_pcbe.c`, `core_pcbe.c`.
  - Attribute encoding tables `perfctr_sparc_attrs` and `perfctr_x64_attrs`; `perfctr_attrs_table` defaults to x86.
  - Core runtime structs: `perf_event_def_t`, `buffer_state_t`, `counter_value_state_t`, `counter_state_t`, `hdrv_pcl_ctx_t`.
  - Global state: `hdrv_pcl_state`, `hdrv_pcl_about`, `global_perf_event_def[MAX_PICS]`.
- Dependencies: system Linux APIs (`perf_event_open`, `mmap`, `fcntl`, `ioctl`, `syscall`, `SIGIO` delivery), plus `hwcdrv.h`/`hwcfuncs.h` contracts and `gethrtime()` from `gp-time.h`.
- Integration role:
  - `hwcdrv_init()` probes kernel support, validates `F_SETOWN_EX`, chooses a CPU-specific event backend, and exposes `hwcdrv_pcl_api`.
  - `hwcdrv_create_counters()` translates `Hwcentry` definitions into `perf_event_attr`.
  - `hwcdrv_start()` creates per-thread perf fds and mmapped ring buffers.
  - `hwcdrv_overflow()` parses `PERF_RECORD_SAMPLE` records on `SIGIO`, estimates multiplexing loss, optionally adapts overflow periods, and restarts counters.
- Risks:
  - Includes `.c` files directly, so compile-unit composition is intentional and tightly coupled.
  - Several comments flag unresolved issues: possible minor leak of `glb_event_def->name`, “figure out what to do on error”, dbx forwarding losing `si_fd`, old-kernel perf bugs, and restart reliability concerns.
  - `hdrv_pcl_state.hwcdef_cnt` is global while `ctr_list` is per-thread; lifecycle mistakes across thread/fork boundaries could misbehave.
  - Buffer parsing is manual and assumes the configured sample layout exactly matches `read_sample()`.
  - `hwcdrv_assign_regnos()` is a stub returning `0`, so register-conflict handling is either deferred elsewhere or absent on Linux.
- Study notes:
  - The overflow path is the key logic: sample decoding, scaling by enabled/running time, error-flag injection, and adaptive `sample_period` doubling.
  - `init_perf_event()` bridges old raw-event encoding with newer `use_perf_event_type/type/config/config1` fields in `Hwcentry`.
  - Linux support appears focused on overflow profiling, not snapshot/sample-read APIs.

## `sources/binutils-gdb/gprofng/common/hwcdrv.h`
- Purpose: public/internal interface definition for hardware-counter drivers, with Linux-vs-Solaris signal selection and libcollector remapping hooks.
- Important symbols/config:
  - `HWCFUNCS_SIGNAL` is `SIGIO` on Linux, `SIGEMT` otherwise.
  - Under `LIBCOLLECTOR_SRC`, many libc/syscall/string functions are macro-remapped to collector wrappers; `free(...)` becomes a no-op macro in that mode.
  - `hwcdrv_api_t` defines the full driver vtable: init/info/MT enable/description/bind/start/overflow/read/restart/suspend/resume/free/per-thread init/fini.
  - Linux-internal definitions: `eventsel_t`, `attr_info_t`, `perfctr_attrs_table`, `hdrv_pcbe_api_t`, `EXTENDED_EVNUM_2_EVSEL`.
- Dependencies: includes `hwcfuncs.h`; when built in collector context it also depends on `collector_module.h` and `libcol_util.h`.
- Integration role: shared contract between generic HWC code (`hwcfuncs.c`), Linux perf driver (`hwcdrv.c`), and in-collector builds. The macro remapping keeps driver code usable both standalone and inside libcollector.
- Risks:
  - Macro substitution under `LIBCOLLECTOR_SRC` materially changes memory-management behavior, especially `free(...)`.
  - Comments/docstrings mention Solaris semantics in a Linux-facing header; callers must choose APIs carefully by platform.
  - `GTXT(x)` becomes identity here in collector mode, so i18n/logging behavior depends on build context.
- Study notes: read this as both API surface and portability shim. The vtable comments are valuable for intended lifecycle order and per-thread expectations.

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

## `sources/binutils-gdb/gprofng/common/hwcfuncs.c`
- Purpose: generic hardware-counter support layer that parses user/descriptor input, buffers init-time error messages, owns active `Hwcentry` state, and dispatches to the selected driver.
- Important symbols/config:
  - Global active-counter state: `hwcdef_cnt`, `hwcdef[MAX_PICS]`, `hwctable[MAX_PICS]`, `cpcN_npics`.
  - Default stub driver functions return failure/no-op; `hwcdrv_default` is used if real driver init fails.
  - Error buffering: `hwcfuncs_errmsg_get()`, `hwcfuncs_int_capture_errmsg()`, `hwcfuncs_int_logerr()`.
  - Parsing helpers: `process_data_descriptor()`, `process_hwcentrylist()`, `hwcfuncs_parse_attrs()`, `hwcfuncs_parse_ctr()`.
  - Driver bootstrap: `get_hwcdrv()` selects `hwcdrv_pcl_api`, calls `hwcdrv_init`, and falls back to default.
- Dependencies: depends on `hwcdrv.h` and `hwcfuncs.h`; externally references `hwcdrv_pcl_api` from `hwcdrv.c`.
- Integration role:
  - Accepts collector-built descriptor strings or direct `Hwcentry` arrays.
  - Normalizes active counter definitions, then calls `hwcdrv_driver->hwcdrv_create_counters()`.
  - Exposes currently bound counters via `hwcfuncs_get_ctrs()`.
- Risks:
  - `clear_hwcdefs()` comment explicitly notes string/reg-list leaks.
  - `process_hwcentrylist()` sets missing `name`/`int_name` to string literals `"NULL"`, which changes ownership expectations.
  - Parsing is delimiter-based and mutates temporary copies; malformed descriptor strings fail late and may leave partial state.
  - Error-message buffering is documented as not MT-safe.
- Study notes:
  - The descriptor format parsed by `process_data_descriptor()` is richer than the legacy doc comment and now includes perf-event type/config/config1 and optional `m<min_time>`.
  - `get_hwcdrv()` is the boundary between generic code and Linux perf implementation.

## `sources/binutils-gdb/gprofng/common/hwcfuncs.h`
- Purpose: public declarations for the generic HWC functions layer, shared data types for counter events/samples, parsing rules, support flags, and error codes.
- Important symbols/config:
  - Collector-prefixed symbol remapping under `LIBCOLLECTOR_SRC`.
  - Event payload types: `hwc_event_t`, `hwc_sample_t`, `hwc_event_samples_t`; reset helpers `HWCFUNCS_SAMPLE_RESET` and `HWCFUNCS_SAMPLE_IS_RESET`.
  - Parsing syntax constants: `HWCFUNCS_PARSE_ATTR='~'`, `HWCFUNCS_PARSE_REGNUM='/'`, `HWCFUNCS_PARSE_VALUE=','`, backtrack prefixes `+`/`-`.
  - Overflow preset macro `HW_INTERVAL_PRESET(x)` converts user interval to preload form.
  - Support bits and error codes (`HWCFUNCS_SUPPORT_*`, `HWCFUNCS_ERROR_*`).
- Dependencies: includes signal/types/stdint headers plus `hwcentry.h` and `gp-time.h`.
- Integration role: shared contract between collectors, drivers, signal handlers, and UI/configuration layers. `hwcdrv.h` builds on top of these definitions.
- Risks:
  - Some comments appear stale versus implementation, especially descriptor-string format details.
  - `HW_INTERVAL_PRESET` assumes unsigned wrap semantics and is tightly coupled to perf-event preload logic.
  - The API exposes non-MT-safe facilities (`hwcfuncs_errmsg_get`, init-time log capture) without enforcement.
- Study notes: start here for the surface API, then read `hwcfuncs.c` for actual parsing/state behavior and `hwcdrv.c` for Linux execution semantics.
