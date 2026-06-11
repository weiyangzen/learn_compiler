# Research: sources/bpf-next/drivers/accel/rocket/Kconfig

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/Kconfig`
- Purpose: build-time config for the Rocket Rockchip NPU DRM accel driver.
- Important symbols/configuration: `CONFIG_DRM_ACCEL_ROCKET` tristate, arch/runtime deps (`ARCH_ROCKCHIP && ARM64`, `ROCKCHIP_IOMMU`, `MMU`), and selected subsystems (`DRM_SCHED`, `DRM_GEM_SHMEM_HELPER`).
- Integration role: enables the `rocket` module and documents the intended UAPI (`include/uapi/drm/rocket_accel.h`) and Mesa userspace.
- Risks/study notes: compile-test support broadens build coverage beyond target hardware.
