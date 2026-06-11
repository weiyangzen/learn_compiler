# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-impl.c

Source group: `group-002047-0cc8e967181b`
Grouped report: `Docs/researches/groups/group-002047-0cc8e967181b_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-impl.c`

- `Purpose:` Vendor/platform quirk layer for the legacy Arm SMMU driver. It overrides register access, reset, context setup, and module init/exit behavior for specific implementations.
- `Important symbols/config:` `calxeda_impl` remaps secure GR0 registers into non-secure aliases. `cavium_impl` works around CN88xx erratum 27704 by globally offsetting ASID/VMID allocation across SMMUs. `arm_mmu500_impl` and `mrvl_mmu500_impl` handle MMU-500-specific reset and Marvell 64-bit access quirks.
- `Key logic:` `arm_mmu500_reset()` clears cache lock, enables TLB bypass behavior for unmatched stream IDs, and optionally disables the next-page prefetcher under `CONFIG_ARM_SMMU_MMU_500_CPRE_ERRATA`. Marvell’s path hides AArch64 page-table format support to avoid broken 64-bit interconnect accesses.
- `Integration role:` `arm_smmu_impl_init()` is the legacy driver’s quirk dispatcher. It selects model-specific behavior first, then DT-compatible integration quirks, then chains into NVIDIA and Qualcomm helpers.
- `Dependencies:` Uses the legacy `arm-smmu.h` API surface and optional Qualcomm/NVIDIA helpers linked by the Makefile.
- `Risks:` These quirks change architectural assumptions such as ASID/VMID numbering and supported page-table formats. Ordering in `arm_smmu_impl_init()` matters because later platform overrides may depend on earlier model selection.
- `Study notes:` This file is useful for contrast with v3’s `impl_ops`: same idea, different extension surface. Focus on how errata are localized into alternate register accessors and init hooks.
