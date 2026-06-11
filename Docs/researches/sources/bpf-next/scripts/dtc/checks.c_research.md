# Research: sources/bpf-next/scripts/dtc/checks.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/checks.c`
- Purpose: validation and fixup engine for dtc’s in-memory device tree, spanning structural, semantic, style, phandle, graph, and bus-specific checks.
- Important symbols/config: `struct check` models a named check with function, severity, status, and prerequisites; macros `WARNING`, `ERROR`, `CHECK` register checks statically; `check_table[]` defines execution universe and option-visible names.
- Dependencies/integration: operates on `struct dt_info`, `struct node`, `struct property` from `dtc.h`; mutates tree state in some passes (`name_properties`, phandle/path fixups, `omit_unused_nodes`, addr/size cell caching).
- Risks: checks are order-dependent and stateful; failed prerequisites mark dependent checks as `PREREQ`; some passes both validate and rewrite data, so reentrancy/reuse of the same tree/check objects is limited.
- Study notes: `parse_checks_option()` toggles severities by name and propagates enable/disable across prerequisite graph; bus-specific logic covers PCI, simple-bus, I2C, SPI, interrupt topology, and graph endpoints.
