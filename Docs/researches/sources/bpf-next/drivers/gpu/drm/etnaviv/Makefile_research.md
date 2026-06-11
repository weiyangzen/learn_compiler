# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/Makefile

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/Makefile`
- Purpose: object list and final module composition for etnaviv.
- Important symbols/configuration: `etnaviv-y` aggregates buffer, parser, cmdbuf, core driver, dump, GEM, GPU, IOMMU/MMU, perfmon, flop-reset, and scheduler objects; `obj-$(CONFIG_DRM_ETNAVIV) += etnaviv.o`.
- Dependencies: tied directly to `CONFIG_DRM_ETNAVIV`.
- Integration role: shows subsystem boundaries inside the driver and confirms `etnaviv_flop_reset.o` is now part of the main build.
- Risks: none in logic, but file order is a quick map of major implementation units.
- Study notes: useful as an index when tracing call flow from ioctl submission down to GPU execution.
