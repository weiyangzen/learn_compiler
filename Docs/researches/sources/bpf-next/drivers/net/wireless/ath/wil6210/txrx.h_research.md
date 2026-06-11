# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/txrx.h

Source group: `group-002770-582094b660b8`
Grouped report: `Docs/researches/groups/group-002770-582094b660b8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/txrx.h`
Purpose: shared Tx/Rx ABI header for legacy and enhanced DMA modes. It defines on-wire/in-memory descriptor layouts, bitfield macros, skb metadata conventions, ring helpers, and the public Tx/Rx function prototypes used across the driver.

Important symbols/configuration:
- Descriptor/address helpers: `wil_desc_addr`, `wil_desc_addr_set`.
- Legacy descriptor structs: `vring_tx_mac`, `vring_tx_dma`, `vring_rx_mac`, `vring_rx_dma`, `vring_tx_desc`, `vring_rx_desc`, unions with EDMA descriptors.
- Bitfield constants for MAC/DMA descriptor programming, e.g. `DMA_CFG_DESC_TX_*`, `RX_DMA_STATUS_*`, `RX_DMA_ERROR_*`.
- EAPOL parsing constants/structs: `WIL_KEY_INFO_*`, `wil_1x_hdr`, `wil_eapol_key`.
- SKB control-buffer ABI: `struct skb_rx_info`, `wil_skb_rxdesc`, `wil_skb_get_cid`, `wil_skb_set_cid`.
- Ring utilities: `wil_ring_is_empty/full`, `wil_ring_next_tail`, `wil_ring_advance_head`, `wil_ring_used_tx`, `wil_ring_avail_tx`, `wil_get_min_tx_ring_id`.
- Tx completion helper `wil_consume_skb` integrates Wi-Fi ack status reporting via `skb_complete_wifi_ack`.

Dependencies/integration:
- Pulls in `wil6210.h` for core types/macros and `txrx_edma.h` so `union wil_tx_desc` / `union wil_rx_desc` can abstract over legacy vs EDMA layouts.
- Inline accessors here are used pervasively by `txrx.c` and `txrx_edma.c`; this header is effectively the datapath contract.

Risks:
- Descriptor structs are packed hardware ABI. Any layout drift or bitfield misuse would silently corrupt DMA behavior.
- `skb->cb` is overloaded for Rx descriptor/status storage and temporary DMA address storage elsewhere; callers must respect lifetime/order.
- `wil_rxdesc_retry` reads bit 31 of `mac.d0`, which shares the extended subtype area comment block; worth double-checking against hardware docs if behavior is suspect.

Study notes:
- This is the best reference for understanding why Tx/Rx code writes specific magic bits.
- `wil_get_min_tx_ring_id()` is the key bridge between legacy and EDMA ring numbering: EDMA reserves ring 0 for Rx.
