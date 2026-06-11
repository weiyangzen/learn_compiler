# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/txrx_edma.h

Source group: `group-002770-582094b660b8`
Grouped report: `Docs/researches/groups/group-002770-582094b660b8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/txrx_edma.h`
Purpose: EDMA hardware ABI header. It defines enhanced descriptor layouts, status message formats, EDMA-specific bit positions, and inline parsing helpers for Rx/Tx status and 64-bit DMA addresses.

Important symbols/configuration:
- Default sizing/IDs: `WIL_RX_SRING_SIZE_ORDER_DEFAULT`, `WIL_TX_SRING_SIZE_ORDER_DEFAULT`, `WIL_RX_BUFF_ARR_SIZE_DEFAULT`, `WIL_DEFAULT_RX_STATUS_RING_ID`, IRQ indices.
- EDMA descriptor structs: `wil_rx_enhanced_desc`, `wil_tx_enhanced_desc`, and subordinate MAC/DMA structs.
- Tx status struct `wil_ring_tx_status`; Rx status structs `wil_rx_status_compressed`, `wil_rx_status_extension`, `wil_rx_status_extended`.
- Parsing helpers: `wil_rx_status_get_cid/tid/mid/eop/length/data_offset/frame_type/fc1/seq/security/checksum`, `wil_tx_desc_get_addr_edma`, `wil_rx_desc_get_addr_edma`.
- DLPF miss/hit flow-ID decoding constants are central to extracting CID/TID from compressed status.

Dependencies/integration:
- Includes only `wil6210.h`, but its inline helpers are consumed throughout `txrx_edma.c` and also via unions in `txrx.h`.
- The checksum helper directly updates `wil_net_stats`, so header logic is not purely passive.

Risks:
- Like `txrx.h`, this is packed hardware ABI; even small field mismatches break DMA/status parsing.
- `wil_rx_status_get_key_id()` extracts one bit only; that matches the compressed format shown here but is narrower than legacy two-bit key ID.
- `wil_rx_status_get_data_offset()` only accepts encodings `0` and `3`; all other hardware values are treated as fatal/unexpected.
- `wil_rx_status_get_retry()` hardcodes retry-present behavior due to missing hardware bit; downstream code must tolerate pessimism.

Study notes:
- This file is the authoritative spec for EDMA status parsing; `txrx_edma.c` is much easier to follow after mapping each helper back to these struct comments.
- The compressed/extended split matters: some callers must branch on `wil->use_compressed_rx_status`.
