# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_rmem.c

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_rmem.c`
- Purpose: coherent DMA allocator for descriptor rings and multi-level backing-store/context memory, including initialization patterns required by firmware.
- Important symbols: `bnge_alloc_ring()`, `bnge_free_ring()`, `bnge_alloc_ctx_mem()`, `bnge_free_ctx_mem()`, `bnge_init_ring_struct()`, plus internal context-page-table builders such as `bnge_alloc_ctx_pg_tbls()` and `bnge_setup_ctxm_pg_tbls()`.
- Dependencies/integration: works with `bnge_ring_mem_info`/`bnge_ctx_mem_type` from `bnge_rmem.h`, uses HWRM backing-store capability/config APIs from `bnge_hwrm_lib.c`, and is called by `bnge_netdev.c` to wire descriptor arrays into DMA memory.
- Risks/study notes: backing-store allocation supports one- and two-level page tables with firmware page-attribute programming. Cleanup paths must match nested allocation depth exactly. Context sizing depends on earlier firmware qcaps values and optional RoCE enablement, so partial/invalid caps can cascade into allocation or programming failures.
