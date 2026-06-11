# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu.h

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu.h`
- Purpose: core register map, bitfields, feature flags, internal structs, and inline helpers for the Arm SMMU driver family.
- Important symbols/config: all `ARM_SMMU_*` register/bit macros, `struct arm_smmu_device`, `arm_smmu_domain`, `arm_smmu_cfg`, `arm_smmu_cb`, `arm_smmu_impl`, helper macros for GR0/GR1/CB addressing, `arm_smmu_lpae_tcr()/tcr2()/vtcr()`, and `__arm_smmu_alloc_bitmap()`.
- Dependencies: Linux IOMMU/io-pgtable infrastructure and relaxed MMIO helpers.
- Integration role: shared ABI between the generic driver and vendor backends; Qualcomm and older Qualcomm secure-IOMMU code both reuse these register definitions.
- Risks: duplicated `ARM_SMMU_RESUME_TERMINATE` macro definition is visible here; `ARM_SMMU_MAX_CBS` statically caps tracked context banks at 128; many helpers assume correct `pgshift/numpage` initialization from probe.
- Study notes: understanding `ARM_SMMU_CB(s, n)` and the `impl` callback table is key, since most vendor specialization happens by overriding these otherwise-generic access paths.
