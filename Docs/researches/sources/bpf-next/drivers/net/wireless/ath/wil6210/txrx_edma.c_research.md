# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/txrx_edma.c

Source group: `group-002770-582094b660b8`
Grouped report: `Docs/researches/groups/group-002770-582094b660b8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/txrx_edma.c`
Purpose: enhanced-DMA (EDMA) datapath implementation. It replaces legacy direct completion semantics with separate Rx/Tx status rings, Rx buffer-ID management, and EDMA-specific descriptor/status parsing, while still plugging into common netif/reorder logic via `wil->txrx_ops`.

Important symbols/configuration:
- Status-ring sizing constants: `WIL_EDMA_TX_SRING_UPDATE_HW_TAIL`, `WIL_EDMA_MAX_DATA_OFFSET`, `MAX_INVALID_BUFF_ID_RETRY`.
- EDMA ring/status lifecycle: `wil_sring_alloc/free`, `wil_tx_init_edma`, `wil_init_rx_sring`, `wil_init_rx_desc_ring`, `wil_ring_alloc_desc_ring`, `wil_ring_free_edma`, `wil_rx_init_edma`, `wil_rx_fini_edma`, `wil_tx_fini_edma`.
- Rx buffer management: `wil_init_rx_buff_arr`, `wil_free_rx_buff_arr`, `wil_ring_alloc_skb_edma`, `wil_move_all_rx_buff_to_free_list`.
- Rx processing: `wil_sring_reap_rx_edma`, `wil_rx_handle_edma`, `wil_rx_error_check_edma`, `wil_rx_crypto_check_edma`, `wil_check_bar`.
- Tx processing: `wil_tx_desc_map_edma`, `__wil_tx_ring_tso_edma`, `wil_tx_sring_handler`, plus ring init helpers for unicast/broadcast.
- Dispatch install: `wil_init_txrx_ops_edma`.

Dependencies/integration:
- Uses shared queue selection, EAPOL completion handling, latency accounting, reorder, and `reverse_memcmp` from common code.
- Depends on EDMA layout/helpers from `txrx_edma.h`, core state from `wil6210.h`, and several EDMA-specific WMI setup commands (`wil_wmi_tx_sring_cfg`, `wil_wmi_rx_sring_add`, `wil_wmi_rx_desc_ring_add`, etc.).
- Common net stack handoff still goes through `wil_netif_rx_any` / `wil_rx_reorder`.

Risks:
- Rx correctness depends on status-ring/descriptor-ring/buffer-ID coordination. Invalid `buff_id` handling is defensive but indicates firmware/HW visibility races.
- `wil_sring_reap_rx_edma` uses `skb->cb` first for saved DMA address, then overwrites it with Rx status; call ordering must remain exact.
- Compressed Rx status cannot be used with SW reorder; init rejects that configuration explicitly.
- EDMA retry information is unavailable (`wil_rx_status_get_retry` always returns `1`), so reorder logic intentionally errs on the safe side.
- Ring modify is unsupported in EDMA (`-EOPNOTSUPP`), which may matter for reassociation flows.

Study notes:
- EDMA splits “payload ownership” (descriptor ring) from “completion metadata” (status rings); that architectural difference explains much of the extra code.
- Compare `wil_tx_sring_handler` with legacy `wil_tx_complete` to see how completion semantics changed.
