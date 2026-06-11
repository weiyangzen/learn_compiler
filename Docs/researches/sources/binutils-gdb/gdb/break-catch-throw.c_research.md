# Research: sources/binutils-gdb/gdb/break-catch-throw.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/break-catch-throw.c`
- Purpose: implements C++ exception catchpoints for `catch throw`, `catch catch`, and `catch rethrow`, plus the `$_exception` convenience variable.
- Important symbols: `struct exception_catchpoint` inherits `code_breakpoint`, not `catchpoint`; `exception_functions[]` pairs SystemTap probe names with `__cxa_*` fallbacks; `re_set` tries probes first, then function locations; `check_status` regex-filters exception types; `fetch_probe_arguments`; `compute_exception`.
- Dependencies: breakpoint/location/probe framework, C++ ABI/typeinfo helpers, regex support, MI/CLI reporting, and program-space relocation of breakpoint locations.
- Integration role: exception events are surfaced as ordinary software breakpoints planted at libstdc++ probes or ABI entry points, with type-based post-filtering.
- Risks: heavily depends on libstdc++ SDT probes or fallback symbol presence; type filtering and `$_exception` both rely on probe arguments being available and well-formed; regexp parsing is simple and stops at a whitespace-delimited `if`.
- Study notes: this is architecturally different from the other catchpoint files because the event source is code locations, not target waitstatus event kinds.
