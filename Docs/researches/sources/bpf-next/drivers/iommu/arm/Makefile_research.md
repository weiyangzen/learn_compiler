# Research: sources/bpf-next/drivers/iommu/arm/Makefile

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/arm/Makefile`
Purpose: top-level build aggregation for ARM IOMMU drivers.

Important symbols/configuration:
- Always descends into `arm-smmu/` and `arm-smmu-v3/` subdirectories via `obj-y += ...`.

Dependencies:
- Kconfig in child directories determines actual objects selected.

Integration role:
- Build-system entry point for the ARM IOMMU subtree.

Risks:
- Minimal; behavior is entirely delegated to subdirectory makefiles.

Study notes:
- This file only establishes subtree structure.
