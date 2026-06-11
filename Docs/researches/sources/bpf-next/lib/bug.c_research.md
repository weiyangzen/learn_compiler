# Research: sources/bpf-next/lib/bug.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bug.c`
- Purpose: generic BUG/WARN metadata lookup and reporting, including module bug tables.
- Important symbols: `find_bug()`, `report_bug_entry()`, `report_bug()`, `bug_get_file_line()`, `generic_bug_clear_once()`; module helpers `module_bug_finalize()` / `module_bug_cleanup()`.
- Dependencies/config: strongly gated by `CONFIG_GENERIC_BUG`, `CONFIG_DEBUG_BUGVERBOSE`, `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_MODULES`, and optional arch format-arg hooks.
- Integration role: decodes trap addresses into `struct bug_entry`, prints warning/BUG diagnostics, honors once semantics, and tracks module-provided bug tables via RCU list.
- Risks: trap/report correctness depends on arch-specific `is_valid_bugaddr()` and emitted table format; module traversal intentionally avoids spinlocks during BUG paths, so structure discipline is critical.
- Study notes: `__report_bug()` is the central policy function; flags such as `BUGFLAG_WARNING`, `BUGFLAG_ONCE`, `BUGFLAG_NO_CUT_HERE`, `BUGFLAG_ARGS` drive behavior.
