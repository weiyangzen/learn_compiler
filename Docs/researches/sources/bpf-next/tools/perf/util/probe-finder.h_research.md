# Research: sources/bpf-next/tools/perf/util/probe-finder.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/probe-finder.h`
- Purpose: declarations and working structs for DWARF-backed probe finding.
- Important symbols: constants `MAX_PROBES`, `MAX_PROBE_ARGS`, magic args `PROBE_ARG_VARS`/`$params`, helper `is_c_varname()`, and state structs `probe_finder`, `trace_event_finder`, `available_var_finder`, `line_finder`.
- Dependencies/config: most API is only present under `HAVE_LIBDW_SUPPORT`; otherwise only `is_known_C_lang()` becomes a trivial false macro.
- Integration role: shared contract between probe finder implementation and probe command layers that consume found events, variables, and source line ranges.
- Risks: `is_c_varname()` is intentionally weak (`TODO`), so nontrivial identifiers are not validated here; state structs expose many mutable fields, so caller/setup discipline matters.
- Study notes: `probe_finder` owns `.cfi_eh` but not `.cfi_dbg`, which explains explicit cleanup in the `.c` file.
