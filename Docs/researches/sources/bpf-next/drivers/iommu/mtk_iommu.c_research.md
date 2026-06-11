# Research: sources/bpf-next/drivers/iommu/mtk_iommu.c

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/mtk_iommu.c`
- Purpose: main MediaTek M4U/IOMMU driver for multiple MM/infra/APU generations, supporting shared or per-bank page tables, per-region IOVA partitioning, runtime PM, and detailed SoC-specific configuration.
- Important symbols: `struct mtk_iommu_plat_data` is the core configuration matrix carrying flags, bank topology, IOVA-region layout, port-to-region masks, and larb remaps; `struct mtk_iommu_data` is per-device state; `struct mtk_iommu_domain` wraps `io_pgtable`.
- Domain model: `mtk_iommu_domain_finalise()` allocates or shares an `ARM_V7S` page table with MTK-specific quirks (`ARM_NS`, `NO_PERMS`, `ARM_MTK_EXT`, optional TTBR extension). Domains can be split by bank or by IOVA region depending on platform data.
- TLB/fault handling: `mtk_iommu_tlb_flush_all()` invalidates globally through bank0; `mtk_iommu_tlb_flush_range_sync()` iterates every shared hardware instance and falls back to full flush on timeout; `mtk_iommu_isr()` decodes fault source, reconstructs 34-bit IOVA/PA where needed, reports faults, clears the interrupt, and flushes.
- Device integration: `mtk_iommu_probe_device()` validates larb topology and adds device-links to SMI larbs; `mtk_iommu_config()` enables/disables ports either by mutating larb MMU masks, updating infra syscon bits, or issuing SMC calls to ATF; `get_resv_regions()` reserves sibling IOVA subregions inside a multi-region domain.
- Platform/configuration: the large `mtk_iommu_plat_data` table encodes behavioral differences such as 4GB mode, bank counts, infra vs MM vs APU type, sub-communication ID width, shared page tables, and special region routing for specific larb/port combinations.
- Dependencies/integration: uses component binding to SMI larbs, runtime PM, syscon/regmap, ARM SMCCC, `io-pgtable`, DT port encodings from `mtk-memory-port.h`, and the generic IOMMU core.
- Risks: correctness is highly data-table-driven; wrong `larbid_remap`, region mask, or bank mask silently misroutes faults or IOVA allocation. `mtk_iommu_attach_device()` only binds `dom->bank` once, so a domain is effectively tied to the first bank seen. IRQs are requested lazily per bank during first attach rather than at probe.
- Study notes: understand three axes separately: hardware type (`MM/INFRA/APU`), page-table sharing (`SHARE_PGTABLE`), and address-space partitioning (regions vs banks). Most complexity comes from their combinations.
