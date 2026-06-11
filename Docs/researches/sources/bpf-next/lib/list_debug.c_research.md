# Research: sources/bpf-next/lib/list_debug.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/list_debug.c`
- Purpose: slow-path validation and reporting helpers for doubly linked list operations under `LIST_HARDENED` / `DEBUG_LIST`.
- Important symbols/configuration: `__list_add_valid_or_report()` and `__list_del_entry_valid_or_report()`, both exported.
- Dependencies/integration: built on `CHECK_DATA_CORRUPTION`, `LIST_POISON*`, and standard `list_head` invariants.
- Risks/study notes: these are diagnostics, not recovery paths; failures signal likely memory corruption or misuse and are phrased for bug/exploit triage.
