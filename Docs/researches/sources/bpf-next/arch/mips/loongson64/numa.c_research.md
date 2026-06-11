# Research: sources/bpf-next/arch/mips/loongson64/numa.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/numa.c`
Purpose: NUMA discovery and memblock/node topology setup for Loongson64. It initializes node masks/distances, reserves kernel/GPU/low memory ranges, maps CPUs to nodes with `__node_cpumask`, and exports `pcibus_to_node()` as always node 0. Risk: topology is derived from firmware counts and fixed formulas (`cores_per_node/package`), so bad firmware or new packaging models would misplace CPUs/memory.
