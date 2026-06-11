# Research: sources/bpf-next/drivers/soc/samsung/exynos-asv.h

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos-asv.h`
Purpose: Shared ASV data structures and helpers.

Important symbols/configuration: `struct exynos_asv_table` is a flat row/column table; `struct exynos_asv_subsys` describes one CPU cluster/subsystem; `struct exynos_asv` stores regmap, two subsystems, voltage callback, selected group/table, optional SG usage, and DT bin override. Inline helpers read table entries, frequency column 0, and voltage columns offset by group.

Dependencies/integration: Included by `exynos-asv.c` and SoC-specific ASV implementations.

Risks/study notes: `subsys[2]` hardcodes support for two subsystems/clusters in the shared structure.
