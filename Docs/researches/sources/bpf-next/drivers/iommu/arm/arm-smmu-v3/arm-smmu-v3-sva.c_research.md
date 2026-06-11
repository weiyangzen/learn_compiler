# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-sva.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-sva.c`
Purpose: ARM SMMUv3 Shared Virtual Addressing implementation using context descriptors, ASID allocation, MMU notifiers, and PASID binding.

Important symbols/configuration:
- `arm_smmu_make_sva_cd()` builds a context descriptor from CPU MMU properties, `mm->pgd`, and device stall capability; with `mm == NULL` it builds a faulting “released” CD.
- MMU notifier ops: `arm_smmu_mm_arch_invalidate_secondary_tlbs()`, `arm_smmu_mm_release()`, `arm_smmu_mmu_notifier_free()`.
- Capability gate: `arm_smmu_sva_supported()` checks SMMU feature bits, page size, OAS, and ASID width against CPU state.
- PASID binding: `arm_smmu_sva_set_dev_pasid()` calls `arm_smmu_set_pasid()` after taking an mm reference.
- Domain lifecycle: `arm_smmu_sva_domain_alloc()`, `arm_smmu_sva_domain_free()`, notifier synchronization helper `arm_smmu_sva_notifier_synchronize()`.

Dependencies:
- MMU notifier API, ARM64 CPU feature registers, arm-smmu-v3 core ASID/domain infrastructure, io-pgtable ARM definitions.

Integration role:
- Provides the SVA-specific domain type and device PASID binding logic for ARM SMMUv3 when `ARM_SMMU_V3_SVA` is enabled.
- Couples CPU ASID/mm semantics to SMMU CDs.

Risks:
- ASID reuse is intentionally allowed before notifier callbacks finish; comment says late invalidations are harmless but this is subtle.
- SVA support depends on tight CPU/SMMU feature matching, including page size and address size.
- Release path keeps CDs valid but translation-disabled to avoid noisy bad-CD faults during dying DMA.

Study notes:
- Distinguish ordinary S1 CDs from SVA CDs: SVA derives directly from a live process `mm` and CPU architectural settings instead of a standalone io-pgtable domain.
