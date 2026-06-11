# Research: sources/bpf-next/drivers/gpu/drm/tegra/drm.c

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/drm.c`
Purpose: top-level Tegra DRM driver: DRM device creation, mode-config setup, atomic commit orchestration, host1x/IOMMU integration, client registration, memory carveout management, file/context lifetime, legacy staging ioctls, and module init/registration.

Important symbols/configuration:
- Atomic path: `tegra_atomic_check()`, `tegra_atomic_commit_tail()`, `tegra_atomic_post_commit()`.
- DRM file/context lifetime: `tegra_drm_open()`, `tegra_drm_postclose()`, `tegra_drm_context_free()`.
- Submission path: `tegra_drm_submit()`, `host1x_reloc_copy_from_user()`.
- IOMMU helpers: `host1x_client_iommu_attach()/detach()`, `tegra_drm_alloc()/free()`, `host1x_drm_wants_iommu()`.
- Probe/remove/shutdown: `host1x_drm_probe()/remove()/shutdown()`.
- Driver tables: `host1x_drm_subdevs`, `drivers[]`, `tegra_drm_driver`.

Dependencies:
- Linux host1x, IOMMU, PM, platform, aperture removal.
- DRM core/atomic/GEM/prime/debugfs/fb/vblank APIs.
- Local display hub/DC/GEM/UAPI helpers from `dc.h`, `drm.h`, `gem.h`, `uapi.h`.

Integration role:
- Central coordinator joining display and accelerator subdrivers under one DRM device.
- Registers host1x and platform subdrivers, exposes render + modeset features, and allocates shared IOMMU/carveout state for clients.

Risks:
- `tegra_atomic_commit_tail()` has separate hub/non-hub paths; correctness depends on matching hardware topology.
- Submission validation is careful about gather/reloc alignment and bounds, but legacy staging ioctls expand surface area considerably.
- IOMMU policy is nuanced; mixed explicit/shared DMA mappings can be fragile across SoC generations.
- Several cleanup paths are deep and conditional; resource ordering matters.

Study notes:
- Read probe in phases: allocate DRM/tegra state, init mode_config/polling, init host1x subdevices, then finalize IOMMU/carveout/display hub and register DRM.
- The staging ioctl block is effectively a legacy UAPI compatibility layer around host1x jobs and Tegra GEM metadata.
