# Research: sources/bpf-next/drivers/iommu/intel/Kconfig

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/intel/Kconfig`
Purpose: Kconfig surface for Intel VT-d support and its optional subsystems. Important settings: `INTEL_IOMMU` selects the generic PT core plus `IOMMU_PT_X86_64` and `IOMMU_PT_VTDSS`, while options such as `INTEL_IOMMU_SVM`, `INTEL_IOMMU_DEBUGFS`, scalable mode default-on, and performance events add capabilities or diagnostics. Integration role: this is where Intel’s driver opts into the new generic page-table backends. Study note: `INTEL_IOMMU` now has an explicit dependency chain on the generic PT library, making that subsystem part of Intel VT-d’s build/runtime model.
