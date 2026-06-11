# Research: sources/binutils-gdb/gdb/ada-tasks.c

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/ada-tasks.c`
Purpose: implements Ada task inspection and task-oriented commands (`info tasks`, `task`, `task apply`) by reading GNAT runtime task-control-block structures from inferior memory.

Important symbols/configuration:
- Runtime symbols: `KNOWN_TASKS_NAME` (`system__tasking__debug__known_tasks`) and `KNOWN_TASKS_LIST` (`system__tasking__debug__first_task`).
- Per-program-space cache: `ada_tasks_pspace_data` stores TCB types/field numbers and CPU offset.
- Per-inferior cache: `ada_tasks_inferior_data` stores task-list source kind, location, and current `task_list`.
- `ada_get_tcb_types_info` discovers GNAT runtime type/field layouts dynamically from debug info.

Dependencies/integration:
- Uses Ada helpers from `ada-lang.h` for field lookup, array coercion, variant/static-record fixing, PTID lookup, and printable-frame selection.
- Integrates with GDB observer system (`normal_stop`, `new_objfile`, `all_objfiles_removed`) to invalidate caches when execution or symbol state changes.
- Uses target hook `target_get_ada_task_ptid` to map Ada runtime thread fields to GDB `ptid_t`.

Risks:
- Strong coupling to GNAT runtime symbol names and field names; stripped or layout-changed runtimes fall back only partially.
- Some field lookups are optional and produce degraded output rather than hard failure, which can hide partial incompatibilities.
- `read_fat_string_value` caches field numbers in function statics, assuming stable fat-string layout during process lifetime.
- Linked-list traversal has no explicit cycle guard; it trusts runtime integrity.

Study notes:
- The core flow is: detect task list format -> discover TCB type layout -> read ATCBs -> synthesize `ada_task_info` -> expose via CLI/MI.
- Command-layer code is mostly thin wrappers around the cached task list; cache invalidation is critical to correctness.
