# Research: sources/bpf-next/drivers/iommu/ipmmu-vmsa.c

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/ipmmu-vmsa.c`
- Purpose: Renesas IPMMU VMSA driver implementing Linux IOMMU domain/device ops, context allocation, micro-TLB programming, fault handling, and platform registration for multiple SoC variants.
- Important symbols: `struct ipmmu_features` captures per-SoC register layout and quirks; `struct ipmmu_vmsa_device` tracks root/leaf MMUs, context bitmap, uTLB assignments, and optional ARM DMA mapping; `struct ipmmu_vmsa_domain` wraps `iommu_domain` plus `io_pgtable` state.
- MMU programming: `ipmmu_domain_init_context()` allocates an `ARM_32_LPAE_S1` page-table backend with `IO_PGTABLE_QUIRK_ARM_NS`; `ipmmu_domain_setup_context()` programs TTBR0/TTBCR/MAIR/IMBUSCR/IMCTR and enables translation; TLB invalidation is coarse-grained via `ipmmu_tlb_flush_all()`.
- Device attachment: `ipmmu_attach_device()` lazily initializes one context per domain, rejects cross-IPMMU sharing, and enables all firmware-described uTLBs in `fwspec->ids`. Identity attach disables uTLBs but does not tear down contexts.
- Platform/configuration: `ipmmu_of_ids[]` selects feature blocks for default, R-Car Gen3, and Gen4 layouts. Root/leaf detection uses `has_cache_leaf_nodes` and `renesas,ipmmu-main`. Non-secure aliasing is enabled on older parts through `IM_NS_ALIAS_OFFSET`.
- Dependencies/integration: uses generic IOMMU core, `io-pgtable`, OF-based device discovery, CPU/IRQ APIs, and optional legacy ARM DMA-IOMMU glue when `CONFIG_ARM && !CONFIG_IOMMU_DMA`. The root MMU services interrupts for active contexts.
- Risks: many explicit `TODO`s remain around uTLB reference counting, ASID choice, device-specific fault attribution, disabling unused contexts, and coherent walks. `ipmmu_iova_to_phys()` is unlocked. `release_device()` drops the shared ARM mapping without visible refcounting, so lifecycle correctness depends on caller discipline.
- Study notes: root-vs-leaf behavior is central. Only non-root MMU instances are registered with the IOMMU core on Gen3-style topologies, while the root still owns contexts and interrupts.
