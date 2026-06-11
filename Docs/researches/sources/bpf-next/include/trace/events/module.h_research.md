# Research: sources/bpf-next/include/trace/events/module.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/module.h`
- Purpose: traces module load/free/reference/request activity when modules are enabled.
- Important symbols: `module_load`, `module_free`, optional `module_get`/`module_put` via `module_refcnt`, and `module_request`; `show_module_flags()` decodes taint bits.
- Dependencies/integration: special `TRACE_SYSTEM` handling under `CREATE_TRACE_POINTS` avoids clashing with `linux/module.h` inclusion patterns. Risk/study note: reference-count events exist only with `CONFIG_MODULE_UNLOAD`.
