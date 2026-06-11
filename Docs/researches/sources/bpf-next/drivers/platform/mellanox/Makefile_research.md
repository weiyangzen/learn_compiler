# Research: sources/bpf-next/drivers/platform/mellanox/Makefile

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/mellanox/Makefile`
- Purpose: build map for Mellanox/Nvidia platform drivers.
- Important symbols/config: one `obj-$(CONFIG_...) += ...` line per driver module, including `mlx-platform.o`, `mlxbf-*`, `mlxreg-*`, and `nvsw-sn2201.o`.
- Dependencies/config: mirrors the Kconfig symbols directly.
- Integration role: confirms the subtree is modular and split across many independent platform drivers.
- Risks: none directly; naming helps locate module outputs when tracing config-to-binary mapping.
- Study notes: useful only as build inventory in this prompt subset.
