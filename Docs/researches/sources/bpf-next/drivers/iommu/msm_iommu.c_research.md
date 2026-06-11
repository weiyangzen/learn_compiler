# Research: sources/bpf-next/drivers/iommu/msm_iommu.c

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/msm_iommu.c`
- Purpose: Qualcomm MSM IOMMU driver for older ARMv7-style hardware, including context-bank programming, MID-to-context routing, fault reporting, and `io-pgtable` integration.
- Important symbols: `struct msm_priv` is the per-domain wrapper with `io_pgtable` ops and attached-IOMMU list; global `qcom_iommu_devices` indexes hardware instances; `msm_iommu_ops` exposes the Linux IOMMU interface.
- Hardware programming: `msm_iommu_reset()` and `__reset_context()` zero global/context registers; `config_mids()` associates bus MIDs with a context bank and ASID; `__program_context()` enables TEX remap, HTW, PRRR/NMRR, fault interrupts, and the MMU.
- Mapping path: `msm_iommu_domain_config()` allocates `ARM_V7S` page-table ops; `msm_iommu_map()/unmap()` serialize page-table updates with `pgtlock`; TLB maintenance iterates every attached hardware instance/context in `__flush_iotlb*()`.
- Device attachment: `qcom_iommu_of_xlate()` resolves an IOMMU instance and records stream IDs into `struct msm_iommu_ctx_dev`; `msm_iommu_attach_dev()` allocates context banks per master, configures MIDs, and programs hardware.
- Fault/debug path: `msm_iommu_fault_handler()` walks all context banks, dumps selected registers via `print_ctx_regs()`, and clears fault bits. It logs but does not surface faults through `report_iommu_fault()`.
- Dependencies/integration: depends heavily on register macros from `msm_iommu_hw-8xxx.h`, device-tree matching, clock control, and `io-pgtable` ARM_V7S helpers. It registers as a builtin platform driver.
- Risks: `msm_iommu_attach_dev()` calls `msm_iommu_domain_config()` on every attach without guarding existing `iop`, which can leak/reinitialize domain state. Fault handling is diagnostic-only. `insert_iommu_master()` warns on repeated stream IDs but prints the loop index instead of the repeated SID value.
- Study notes: unlike newer drivers, this one manually manages multi-instance attachment through global lists rather than per-device firmware specs alone.
