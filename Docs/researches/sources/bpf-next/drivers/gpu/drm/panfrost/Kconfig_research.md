# Research: sources/bpf-next/drivers/gpu/drm/panfrost/Kconfig

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/Kconfig`
- Purpose: Kconfig entry enabling the Panfrost DRM driver for ARM Mali Midgard/Bifrost GPUs.
- Important symbols/config: `CONFIG_DRM_PANFROST` is tristate; depends on `DRM`, `MMU`, ARM/ARM64 or `COMPILE_TEST`, and excludes `GENERIC_ATOMIC64`; selects DRM scheduler, GEM shmem helper, IOMMU LPAE support, devfreq, and coredump support.
- Dependencies/integration/risks/study: this file expresses the driver’s subsystem footprint up front: GEM shmem, devfreq/thermal, IOMMU, and scheduler are non-optional once built.
