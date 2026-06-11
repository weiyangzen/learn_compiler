# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm.h

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm.h`
- Purpose: public HWRM transport interface and layout constants for the request/response DMA window.
- Important symbols/configuration: `enum bnge_hwrm_ctx_flags`, `struct bnge_hwrm_ctx`, `enum bnge_hwrm_wait_state`, `struct bnge_hwrm_wait_token`, DMA layout constants like `BNGE_HWRM_DMA_SIZE`, `BNGE_HWRM_RESP_OFFSET`, `BNGE_HWRM_CTX_OFFSET`, timeout constants, and helper macro `bnge_hwrm_req_init()`.
- Dependencies/integration: includes `linux/bnge/hsi.h` for firmware wire structs and is consumed by both `bnge_hwrm.c` and every HWRM caller in `bnge_hwrm_lib.c`.
- Risks/study notes: the fixed `2 * PAGE_SIZE` DMA envelope is central to request sizing and slice allocation; callers must respect `BNGE_HWRM_CTX_OFFSET` and `BNGE_HWRM_MAX_REQ_LEN` semantics. `BNGE_HWRM_NO_CMPL_RING` is `-1`, so signed/unsigned conversions matter.
