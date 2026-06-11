# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/txrx.c

Source group: `group-002770-582094b660b8`
Grouped report: `Docs/researches/groups/group-002770-582094b660b8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/txrx.c`
Purpose: main legacy-DMA Tx/Rx datapath for `wil6210`, plus common netdev-facing logic reused by EDMA via `wil->txrx_ops`. It owns ring allocation/free, skb DMA mapping, Rx reap/refill, Tx submission/completion, queue stop/wake policy, EAPOL/PTK rekey handling, and final delivery into Linux networking or reorder logic.

Important symbols/configuration:
- Module params `rx_align_2`, `rx_large_buf`, global `drop_if_ring_full`; these change Rx buffer layout/size and Tx backpressure behavior.
- Watermark helpers `wil_ring_wmark_low/high`, `wil_ring_avail_low/high` drive `netif_tx_stop_all_queues` / `netif_tx_wake_all_queues`.
- Legacy ring lifecycle: `wil_vring_alloc`, `wil_vring_free`, `wil_rx_init/fini`, `wil_vring_init_tx`, `wil_vring_init_bcast`, `wil_tx_vring_modify`.
- Rx path: `wil_vring_alloc_skb`, `wil_vring_reap_rx`, `wil_rx_refill`, `wil_rx_handle`, `wil_netif_rx_any`, `wil_netif_rx`.
- Tx path: `__wil_tx_ring`, `__wil_tx_vring_tso`, `wil_tx_ring`, `wil_start_xmit`, `wil_tx_complete`.
- Security/rekey: `reverse_memcmp`, `wil_rx_crypto_check`, `wil_rx_error_check`, `wil_rx_handle_eapol`, `wil_tx_complete_handle_eapol`, `wil_enable_tx_key_worker`.

Dependencies/integration:
- Depends heavily on descriptor definitions and helpers from `txrx.h`, device state and stats from `wil6210.h`, and firmware control via WMI (`wmi_call`, `wmi_rx_chain_add`, `wmi_add_cipher_key`, BA setup helpers).
- Integrates with Linux net/core APIs: SKBs, DMA API, NAPI/GRO, radiotap, checksum offload, VLAN parsing, `dev_queue_xmit`, `eth_type_trans`.
- `wil_init_txrx_ops_legacy_dma` installs this file’s routines into the per-device `wil_txrx_ops` dispatch table.

Risks:
- Concurrency is delicate: per-ring spinlocks, `wil->mutex`, NAPI synchronization, and queue-state lock must stay consistent; several comments document races around DU bits and ctx zeroing.
- Rx CID recovery for AP/P2P_GO when hardware CID is only 3 bits depends on matching transmitter MAC; wrong/missing station state drops frames.
- TSO path is complex and descriptor-count sensitive; mapping failures unwind manually.
- Monitor-mode Rx headroom allocation is explicitly incompatible with simultaneous non-monitor VIFs.
- `wil_find_tx_bcast_2` duplicates and immediately `dev_kfree_skb_any(skb2)` after `wil_tx_ring`; this relies on `wil_tx_ring` taking its own skb ref on success.

Study notes:
- Read this with `txrx.h` open; almost every descriptor bit write has a matching macro there.
- The driver separates “common policy” (`wil_start_xmit`, queue flow control, EAPOL handling) from DMA-flavor mechanics through `wil->txrx_ops`.
- Legacy Rx stores the full `vring_rx_desc` in `skb->cb`; later reorder/netif helpers consume it.
