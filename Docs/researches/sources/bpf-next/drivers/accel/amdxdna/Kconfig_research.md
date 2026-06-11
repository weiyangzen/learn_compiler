# Research: sources/bpf-next/drivers/accel/amdxdna/Kconfig

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/Kconfig`
- Purpose: configuration entry for AMD’s AI Engine/NPU accel driver.
- Important symbols/configuration: `config DRM_ACCEL_AMDXDNA` as `tristate`, requiring `AMD_IOMMU`, `DRM_ACCEL`, `PCI && HAS_IOMEM`, `X86_64`, and selecting `DRM_SCHED`, `DRM_GEM_SHMEM_HELPER`, `FW_LOADER`, `HMM_MIRROR`.
- Dependencies/integration: this is tightly bound to x86 PCI systems with IOMMU/HMM support and DRM scheduler/GEM infrastructure.
- Risks: strong dependency set suggests the driver relies on advanced memory-management features; enabling it without matching platform support should be blocked here.
- Study notes: help text explicitly targets AMD Ryzen AI 300-class integrated NPUs.
