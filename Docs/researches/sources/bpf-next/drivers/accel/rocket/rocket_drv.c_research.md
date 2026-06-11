# Research: sources/bpf-next/drivers/accel/rocket/rocket_drv.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_drv.c`
- Purpose: top-level Rocket DRM/platform driver, including file open/close, IOMMU-domain lifetime per client, facade-device registration, per-core probe/remove, and runtime PM ops.
- Important symbols/configuration: global singleton-like `drm_dev` and `rdev`, `rocket_iommu_domain` refcounting, DRM ioctl table (`CREATE_BO`, `SUBMIT`, `PREP_BO`, `FINI_BO`), and runtime suspend/resume hooks.
- Dependencies: platform driver/DT matching, Rocket device/core/GEM/job modules, DRM accel, IOMMU, PM runtime.
- Integration role: exposes one DRM node for all cores while each open file gets its own IOMMU domain and scheduler entity.
- Risks: singleton globals mean only one Rocket facade instance is assumed; `rocket_probe()` uses `rocket_device_init(drm_dev, ...)` with a `platform_device *` argument matching the helper signature but conceptually representing the facade device, not the probed core; job submission loop later ignores per-job return values.
