# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu.c

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu.c`
- Purpose: the generic Arm SMMUv1/v2 driver implementing probe/reset, context-bank setup, stream-map management, attach/detach, fault handling, TLB maintenance, and IOMMU core integration.
- Important symbols/config: module params `force_stage` and `disable_bypass`; runtime-PM helpers; `__arm_smmu_tlb_sync()` plus S1/S2 flush ops; `arm_smmu_read/print_context_fault_info()` and default fault handlers; `arm_smmu_init_domain_context()`; `arm_smmu_write_context_bank()`; stream-map allocation (`arm_smmu_find_sme`, `arm_smmu_master_alloc_smes`); `arm_smmu_device_probe()/reset()`, and `arm_smmu_ops`.
- Dependencies: io-pgtable backends, IOMMU core, OF/ACPI/IORT, PCI/FSL MC grouping, runtime PM, `dma-iommu.c`, and vendor impl entry points such as `qcom_smmu_impl_init()`.
- Integration role: this is the framework driver. Vendor files plug in via `struct arm_smmu_impl` callbacks for config probe, reset, TLB sync, context fault policy, context-bank allocation, S2CR writes, and SCTLR programming.
- Risks: large quirk surface across DT, ACPI, legacy bindings, and vendor hooks; domain initialization is delicate because IRQs are requested only after page tables and context banks are ready; hard translation (`arm_smmu_iova_to_phys_hard`) is only used for stage-1 domains with `ARM_SMMU_FEAT_TRANS_OPS`.
- Study notes: good anchor points are `arm_smmu_device_cfg_probe()` for capability discovery, `arm_smmu_init_domain_context()` for stage/format selection, and `arm_smmu_attach_dev()` for how per-device stream mappings become context-bank translations.
