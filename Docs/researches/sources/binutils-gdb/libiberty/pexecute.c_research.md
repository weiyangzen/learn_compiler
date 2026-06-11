# Research: sources/binutils-gdb/libiberty/pexecute.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/pexecute.c`
- Purpose: compatibility layer that reimplements legacy `pexecute`/`pwait` on top of newer `pex_*` APIs.
- Important symbols/configuration: static globals `pex` and `idx`, plus public `pexecute` and `pwait`. Legacy flags are translated to `PEX_USE_PIPES`, `PEX_LAST`, and `PEX_SEARCH`.
- Dependencies: `config.h`, `libiberty.h`, `pex_init`, `pex_run`, `pex_get_status`, `pex_free`, `XNEWVEC`, and `free`.
- Integration role: preserves older libiberty process-launch API for callers not yet migrated to `pex_*`.
- Risks: global singleton state means only one execution chain can be active at a time, making this non-reentrant and thread-hostile. The implementation now requires status retrieval in order for automatic teardown semantics to line up cleanly.
- Study notes: the returned “pid” is not a real PID; it is a one-based index into the status array. Error reporting is string-format oriented (`errmsg_fmt`, `errmsg_arg`) because that matches the older API contract.
