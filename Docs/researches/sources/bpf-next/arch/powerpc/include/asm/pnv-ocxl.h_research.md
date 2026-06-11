# Research: sources/bpf-next/arch/powerpc/include/asm/pnv-ocxl.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pnv-ocxl.h`
Purpose: PowerNV/OpenCAPI/OCXL platform API for PCI device setup, translation control, SPA management, and TLB invalidation.

Important symbols/configuration: defines transport-layer template/rate constants, ATSD register offsets and bitfields (`PNV_OCXL_ATSD_LNCH_*`, `AVA`, `STAT`), and prototypes for actag/PASID/TL configuration and LPAR mapping.

Dependencies: Linux PCI core and bitfield macros; implementations are elsewhere.

Integration role: gives OCXL drivers a platform-specific contract for programming PowerNV facilities that generic PCI APIs do not cover.

Risks: many interfaces pass raw MMIO mappings or physical addresses (`rate_buf_phys`, `arva`) and expect exact sizes; ATSD bit definitions are low-level and easy to misuse if field packing is wrong.

Study notes: `pnv_ocxl_tlb_invalidate()` likely depends on the `map_lpar()`-returned ARVA window; `PNV_OCXL_ATSD_TIMEOUT` suggests synchronous invalidation waits are bounded.
