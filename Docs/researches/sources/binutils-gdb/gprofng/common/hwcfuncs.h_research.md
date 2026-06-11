# Research: sources/binutils-gdb/gprofng/common/hwcfuncs.h

Source group: `group-000456-1aa00e272930`
Grouped report: `Docs/researches/groups/group-000456-1aa00e272930_research.md`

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
