# Research: sources/bpf-next/tools/perf/util/debug.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/debug.c`
- Purpose: perf-wide debugging/verbosity plumbing, dump helpers, and optional stack dumping.
- Important symbols/config:
  - Global knobs: `verbose`, `dump_trace`, `quiet`, `debug_ordered_events`, `debug_data_convert`, `debug_kmaps`, `debug_peo_args`, `debug_type_profile`.
  - `debug_file()`, `debug_set_file()`, `debug_set_display_time()` control output target and timestamps.
  - `eprintf()`/`veprintf()` and `eprintf_time()` gate logs by verbosity/debug sublevel.
  - `trace_event()` prints raw perf events in hex when `dump_trace` is enabled.
  - `perf_debug_option()` parses `--debug` suboptions; `perf_quiet_option()` suppresses them.
  - `dump_stack()` / `__dump_stack()` attempt symbolized stack dumps, with `backtrace()` fallback.
- Dependencies:
  - UI/browser helpers, color printing, binary printer, symbol/machine/thread resolution, libtraceevent loglevel API when available.
- Integration role: centralized debug backend used by macros in `debug.h` and many util subsystems.
- Risks:
  - Global mutable debug state is process-wide.
  - `__dump_stack()` comments explicitly note async-safety limitations despite signal-handler use.
- Study notes:
  - `perf_debug_setup()` installs wrappers into `libapi_set_print()`, so non-perf library diagnostics route through perf’s verbosity model.
