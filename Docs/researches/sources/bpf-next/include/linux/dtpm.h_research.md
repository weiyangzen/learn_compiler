# Research: sources/bpf-next/include/linux/dtpm.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dtpm.h`
Defines the Dynamic Thermal Power Management core data structures and registration API. Important symbols are `struct dtpm`, `struct dtpm_ops`, `struct dtpm_subsys_ops`, `struct dtpm_node`, and APIs such as `dtpm_register()`, `dtpm_unregister()`, `dtpm_create_hierarchy()`, and `dtpm_update_power()`. Dependencies center on the powercap subsystem and device tree nodes; integration role is a hierarchical power-budgeting framework where DTPM zones wrap subsystem-specific power control. Risks/study notes: only one constraint is currently sized (`MAX_DTPM_CONSTRAINTS`), tree relationships are explicit parent/children/sibling lists, and subsystem-specific setup is callback-driven.
