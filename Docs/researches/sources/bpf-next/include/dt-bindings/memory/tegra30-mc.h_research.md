# Research: sources/bpf-next/include/dt-bindings/memory/tegra30-mc.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/memory/tegra30-mc.h`
Purpose: Tegra30 DT constants for memory-controller software groups, reset lines, and MC client IDs. Important symbols: `TEGRA_SWGROUP_*`, `TEGRA30_MC_RESET_*`, and `TEGRA30_MC_*` client enumerations. Dependencies/integration: used by Tegra30 DT nodes and memory-controller code that configures carveouts, resets, or access groups. Risks/study notes: numbering is dense and positional, so mistakes are easy to make when matching TRM tables; there is no type structure, only raw integer contracts.
