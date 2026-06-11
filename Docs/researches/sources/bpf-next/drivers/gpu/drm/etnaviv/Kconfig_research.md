# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/Kconfig

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/Kconfig`
- Purpose: build-time configuration for the etnaviv DRM driver and optional thermal throttling.
- Important symbols/configuration: `CONFIG_DRM_ETNAVIV` depends on `DRM` and `MMU`, selects `SHMEM`, `SYNC_FILE`, `TMPFS`, `WANT_DEV_COREDUMP`, `DRM_SCHED`, and optionally `CMA`/`DMA_CMA`; `CONFIG_DRM_ETNAVIV_THERMAL` defaults to `y` and selects `THERMAL`.
- Dependencies: kernel DRM, MMU, GEM/shmem-style memory, GPU scheduler, and optional thermal framework.
- Integration role: encodes the driver’s required kernel subsystems and optional throttling feature gate.
- Risks: the help text makes thermal throttling sound optional, but default is enabled and SoC safety depends on it.
- Study notes: this file shows etnaviv is render/GEM-oriented and expects devcoredump and scheduler support.
