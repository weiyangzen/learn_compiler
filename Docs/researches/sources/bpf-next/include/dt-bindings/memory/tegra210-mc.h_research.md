# Research: sources/bpf-next/include/dt-bindings/memory/tegra210-mc.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/tegra210-mc.h`
Purpose: Tegra210 MC header combining SWGROUP IDs, reset IDs, and MC client IDs, with later blocks like NVDEC, APE, NVJPG, SE, AXIAP, ETR, and TSECB added. No includes. Risks/study notes: it reuses common Tegra macro families but with Tegra210-specific enum contents, so cross-generation substitution is unsafe.
