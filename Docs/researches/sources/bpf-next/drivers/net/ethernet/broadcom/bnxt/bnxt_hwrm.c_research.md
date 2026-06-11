# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwrm.c

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwrm.c`
- Purpose: central resource-managed implementation of the BNXT HWRM command transport, including request allocation, ownership, DMA slice allocation, request replacement, send/wait logic, and token tracking for completion.
- Important symbols/config: `struct bnxt_hwrm_ctx` lifecycle via `__hwrm_req_init()`, `hwrm_req_hold()`, `hwrm_req_drop()`, `hwrm_req_dma_slice()`, `hwrm_req_replace()`; send path in `__hwrm_send()`; wait-token helpers `__hwrm_acquire_token()`/`hwrm_update_token()`.
- Dependencies: DMA pool/coherent allocation, BAR MMIO writes, firmware health checks, RCU-protected pending token list, and HSI short-command/HWRM structures.
- Integration role: almost every firmware-facing subsystem in this driver depends on this layer; it hides buffer management and response lifetime rules while enforcing request ownership semantics.
- Risks: this is concurrency- and ABI-critical. Sentinel validation catches misuse but failures indicate software bugs. Timeout/polling behavior, short-command selection, deferred-token handling, and slice allocation rules must stay aligned with firmware semantics.
- Study notes: understand the ownership model first: unheld requests are consumed by `hwrm_req_send()`, held requests must be explicitly dropped. Then study how in-buffer slices differ from external coherent allocations.
