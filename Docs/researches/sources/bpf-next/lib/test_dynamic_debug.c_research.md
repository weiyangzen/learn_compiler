# Research: sources/bpf-next/lib/test_dynamic_debug.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_dynamic_debug.c`
- Purpose: exercise dynamic debug classmaps and class-based `pr_debug` routing through a dedicated module parameter trigger.
- Important symbols: `param_ops_do_prints`, `DD_SYS_WRAP`, four `DECLARE_DYNDBG_CLASSMAP(...)` instances, enums for disjoint bits/names and level numerics/names, `prdbg(SYM)`, `do_cats()`, `do_levels()`.
- Dependencies/config: depends on kernel dynamic debug support, `param_ops_dyndbg_classes`, module param callbacks, and `__pr_debug_cls`.
- Integration role: self-test module for sysfs-driven dynamic debug class filtering and verbosity handling.
- Risks/study notes: comments document fragile invariants between enum values, class names, and map bases; changing bases can collide in the shared class-id space.
