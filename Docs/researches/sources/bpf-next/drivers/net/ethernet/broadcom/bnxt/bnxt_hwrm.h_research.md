# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwrm.h

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwrm.h`
- Purpose: public API and constants for the HWRM transport layer.
- Important symbols/config: `enum bnxt_hwrm_ctx_flags`, `struct bnxt_hwrm_ctx`, `struct bnxt_hwrm_wait_token`, sizing/timeout macros (`BNXT_HWRM_DMA_SIZE`, `BNXT_HWRM_RESP_OFFSET`, `HWRM_CMD_MAX_TIMEOUT`, `HWRM_VALID_BIT_DELAY_USEC`), helpers `bnxt_cfa_hwrm_message()` and `bnxt_kong_hwrm_message()`.
- Dependencies: HSI request IDs/targets, core driver state such as `bp->fw_cap` and max request sizes.
- Integration role: defines the transport contract used throughout the driver, including the `hwrm_req_init()` macro and the special short `HWRM_FUNC_CFG` initializer.
- Risks: the buffer layout macros are tightly coupled to `bnxt_hwrm.c`; changing one without the other would break request/response placement. Channel-routing helpers also affect which mailbox is used.
- Study notes: this header is the quickest way to understand HWRM request memory layout and the distinction between Chimp vs Kong channels.
