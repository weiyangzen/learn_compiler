# Research: sources/bpf-next/include/dt-bindings/memory/tegra234-mc.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/memory/tegra234-mc.h`
Purpose: DT binding constants for Tegra234 memory-controller clients, stream IDs, and interconnect dummy IDs. Important symbols: `TEGRA234_SID_*` split across ISO/NISO0/NISO1/shared domains, very large `TEGRA234_MEMORY_CLIENT_*` numeric map, and `TEGRA_ICC_MC_CPU_CLUSTER*` dummy ICC IDs. Dependencies/integration: consumed by Tegra DTs and MC/SMMU/interconnect drivers that need stable numeric IDs; the same small SID values intentionally recur across different SID domains, so the domain context matters. Risks/study notes: this is ABI-like data, so renumbering is breaking; there are naming oddities worth double-checking in consumers, e.g. `TEGRA234_MEMORY_CLIENT_SUE1WR` and comments like “FLACON”, which may indicate historical typos preserved for compatibility.
