# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_rmem.h

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_rmem.h`
- Purpose: shared definitions for DMA ring-memory layout, BNGE-supported page sizes, backing-store context types, and ring metadata used across allocators and setup code.
- Important symbols/configuration: `struct bnge_ring_mem_info`, `struct bnge_ctx_pg_info`, `struct bnge_ctx_mem_type`, `struct bnge_ctx_mem_info`, `struct bnge_ring_struct`, page-size selection macros (`BNGE_PAGE_SHIFT`, `BNGE_RX_PAGE_SHIFT`, `BNGE_PAGE_SIZE`), context-type IDs (`BNGE_CTX_*`), and page-table attribute helper `BNGE_SET_CTX_PAGE_ATTR()`.
- Dependencies/integration: consumed by `bnge_rmem.c`, `bnge_hwrm_lib.c`, `bnge_netdev.c`, and `bnge_resc.h`; also depends on HSI backing-store type IDs and request bit definitions.
- Risks/study notes: compile-time page-size selection is nontrivial and feeds descriptor counts everywhere else. The header encodes firmware type numbering directly, so any HSI drift would affect the entire backing-store path.
