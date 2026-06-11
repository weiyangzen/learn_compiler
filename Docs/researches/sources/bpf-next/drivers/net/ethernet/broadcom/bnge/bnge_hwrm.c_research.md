# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm.c

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_hwrm.c`
- Purpose: core HWRM transport engine. It allocates request/response DMA buffers, validates request ownership via a sentinel, sends mailbox commands through BAR registers, waits for either completion-ring or direct DMA responses, maps firmware errors to Linux `errno`, and frees or preserves request context.
- Important symbols: `struct bnge_hwrm_ctx` is managed indirectly here; `bnge_hwrm_req_create()`, `bnge_hwrm_req_hold()`, `bnge_hwrm_req_drop()`, `bnge_hwrm_req_send()`, `bnge_hwrm_req_dma_slice()`, `bnge_hwrm_req_replace()`, and internal `__hwrm_send_ctx()`. `bnge_cal_sentinel()` and `__hwrm_ctx_get()` provide the main safety checks.
- Dependencies/integration: depends on `bnge_hwrm.h` constants, DMA pool setup on `bd->hwrm_dma_pool`, BAR0 mailbox registers, and firmware request/response structs from `linux/bnge/hsi.h`. All higher-level HWRM library calls in `bnge_hwrm_lib.c` build on this file.
- Risks/study notes: request lifetime is subtle: requests not “held” are auto-invalidated on send, while held requests must be explicitly dropped. Timeout behavior is split between completion-ring and polled modes. `BNGE_HWRM_FULL_WAIT` exists in the API flags but is not used in this transport path yet. KONG channel types are defined in headers, but send path currently hardcodes CHIMP.
