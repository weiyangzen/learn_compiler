# Research: sources/bpf-next/include/linux/resource_ext.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/resource_ext.h`
Purpose: helper structures and list-management interfaces for resource windows and resource lists used by ACPI/PNP/PCI host bridge style code. Important symbols are `struct resource_win`, `struct resource_entry`, creation/free helpers, and list iteration macros like `resource_list_for_each_entry()`. Integration role is to manage translated resources where CPU-visible and bus-visible addresses differ via `offset`. Risks are mostly ownership-related: `resource_entry` can either point at external `res` or use embedded `__res`, so callers need clear lifecycle discipline.
