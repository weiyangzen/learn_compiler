# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_regs.h

Source group: `group-000991-df6af50af6d6`
Grouped report: `Docs/researches/groups/group-000991-df6af50af6d6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_regs.h`
Purpose: top-level Gaudi ASIC register umbrella header. It aggregates many block-specific auto-generated register and mask headers, then adds a smaller set of hand-maintained convenience macros for cross-block addresses and status/control offsets.

Important symbols/configuration:
- Includes register maps for major Gaudi blocks: PSOC, CPU IF, MMU/STLB, DMA0-7 QM/core, MME0-3 control/QM, TPC0-7 config/QM, DMA IF, NIF/SIF routers, NIC QM blocks.
- Includes selected mask headers only for representative blocks (`dma0_*`, `mme0_qm_masks.h`, `tpc0_*`, `psoc_global_conf_masks.h`), suggesting reuse of shared bit layouts across identical block instances.
- Defines common ECC offsets and clear bits:
  - `GAUDI_ECC_*_OFFSET`
  - `GAUDI_ECC_MEM_INFO_CLR_SERR_MASK`, `..._DERR_MASK`
- Defines standalone MMIO addresses for sync managers, SIF/NIF LBW protection registers, DMA IF weights, MME SBAB/ACC signals, PCIe/PLL/PSOC/GIC registers.

Dependencies:
- Directly depends on all included per-block headers.
- Uses `BIT(8)`/`BIT(9)` without defining `BIT`; this relies on an upstream/transitive kernel macro include.

Integration role:
- Acts as the canonical include for driver code that needs broad Gaudi register visibility without pulling each block header individually.
- The hand-authored macros bridge gaps not covered by the generated per-block headers, especially fabric/router, ECC, PCIe, and PLL-related addresses.

Risks:
- Mixed provenance: most content is generated indirectly via includes, but the local defines are manual and can drift from hardware specs.
- Sparse mask coverage at this level may hide an assumption that block instances are layout-identical.
- Address-only macros provide no typing or field semantics; misuse is easy.

Study notes:
- Treat this file as the Gaudi register index, not the semantic source of truth.
- Repeated address families show Gaudi’s replicated topology: 8 SIF/NIF routers, 4 MME blocks, 4 sync managers, multiple DMA IF quadrants.
