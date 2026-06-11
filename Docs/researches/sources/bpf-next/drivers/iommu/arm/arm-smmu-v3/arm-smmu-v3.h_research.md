# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h

Source group: `group-002047-0cc8e967181b`
Grouped report: `Docs/researches/groups/group-002047-0cc8e967181b_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h`

- `Purpose:` Public/private header for the SMMUv3 driver family. It defines MMIO register layouts, hardware bitfields, queue/descriptor formats, core data structures, feature flags, and cross-file APIs.
- `Important symbols/config:` Register/bit macros cover IDR/CR/IRQ/GERROR/STRTAB/CMDQ/EVTQ/PRIQ spaces. Feature flags live in `ARM_SMMU_FEAT_*`; quirks/options in `ARM_SMMU_OPT_*`. Queue sizing and layout are controlled by `Q_*`, `CMDQ_*`, `EVTQ_*`, `PRIQ_*`.
- `Descriptor and queue ABI:` `struct arm_smmu_ste`, `struct arm_smmu_cd`, `struct arm_smmu_cmdq_ent`, and related masks are the hardware-facing binary contract. `CMDQ_OP_*`, `STRTAB_STE_*`, and `CTXDESC_CD_*` definitions are what the C file packs into little-endian qwords.
- `Core state structs:` `arm_smmu_device` owns features, queues, stream table config, VMID allocator, and implementation hooks. `arm_smmu_master` tracks per-device SIDs/CD table/ATS state. `arm_smmu_domain` tracks io-pgtable ops, invalidation arrays, attached devices, and stage-specific IDs.
- `Invalidation representation:` `arm_smmu_inv` and `arm_smmu_invs` encode the driver’s per-domain invalidation plan, including ATS-specific entries and `users` reference counts used during attach/detach merging and purging.
- `Implementation extensibility:` `struct arm_smmu_impl_ops` is the v3 vendor extension seam. It supports secondary command queues, implementation-specific reset/setup/removal, iommufd hardware info, and virtual IOMMU initialization.
- `Conditional integration:` Multiple APIs are compiled behind `CONFIG_ARM_SMMU_V3_SVA`, `CONFIG_TEGRA241_CMDQV`, and `CONFIG_ARM_SMMU_V3_IOMMUFD`; stub fallbacks make the main C file simpler by preserving call sites.
- `Risks:` Many constants are architectural ABI; changing masks or struct layout would silently break HW programming. The header mixes driver-private policy with externally visible KUnit/iommufd interfaces, so refactors have broad blast radius.
- `Study notes:` Treat this as the map for the `.c` file. Understanding `arm_smmu_cmdq_ent`, `arm_smmu_device`, `arm_smmu_master`, `arm_smmu_domain`, and `arm_smmu_impl_ops` makes the implementation much easier to follow.
