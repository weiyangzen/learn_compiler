# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/htt.h

Source group: `group-002722-375ff7a9ab1b`
Grouped report: `Docs/researches/groups/group-002722-375ff7a9ab1b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htt.h`

Purpose: HTT protocol and host-side definitions. It describes host-to-target and target-to-host message formats, RX/TX descriptor structures, ring setup/config messages, peer/security/event payloads, TX-fetch and queue-state machinery, RX descriptor abstraction, and the main `struct ath10k_htt` runtime state.

Important symbols/configuration:
- Protocol enums: `enum htt_h2t_msg_type`, firmware-specific T2H enums, normalized `enum htt_t2h_msg_type`.
- TX descriptors and flags: `struct htt_data_tx_desc`, `_64`, checksum/TID/peer flags, `HTT_DATA_TX_EXT_TID_*`.
- RX ring configuration: `struct htt_rx_ring_setup_*`, `enum htt_rx_ring_flags`, ring size/fill constants.
- Aggregation defaults: `ATH10K_HTT_MAX_NUM_AMSDU_DEFAULT`, `ATH10K_HTT_MAX_NUM_AMPDU_DEFAULT`.
- RX indication and peer/control events: `struct htt_rx_indication`, `htt_rx_flush`, `htt_rx_peer_map`, `htt_security_indication`, `htt_rx_addba`/`delba`, `htt_data_tx_completion`, `htt_mgmt_tx_completion`, `htt_tx_fetch_*`, `htt_tx_mode_switch_*`, `htt_peer_tx_stats`.
- Host runtime: `struct ath10k_htt` contains RX ring DMA state, pending TX accounting, txdone FIFO, completion queues, DMA-backed fragment/tx buffers, optional host queue-state sharing, and ops tables.
- RX descriptor abstraction: `struct ath10k_htt_rx_desc_ops` plus inline accessors and concrete descriptor layouts `htt_rx_desc_v1` / `v2`.

Dependencies:
- Includes mac80211, DMA, hashtable, kfifo, and ath10k-local headers `htc.h`, `hw.h`, `rx_desc.h`.
- Many packed structs are firmware ABI definitions; helpers depend on little-endian conversion macros.

Integration role:
- This is the authoritative HTT contract shared across TX, RX, rate control, reorder, offload, and debugging code.
- It centralizes both on-wire structures and the host bookkeeping needed to manage DMA rings and outstanding MSDUs.

Risks:
- Packed binary layout is extensive and hardware/firmware sensitive; even small field changes would break device communication.
- Several helpers default to v1 RX descriptor interpretation when ops are absent; new hardware support must override enough getters to avoid silent misreads.
- Queue-state, fetch, and in-order RX features are optional and version-specific, so feature gating must remain consistent with firmware capabilities.
- The code assumes `RX_HTT_HDR_STATUS_LEN == 64` across all descriptor layouts; this is a strong cross-file invariant.

Study notes:
- Read `struct ath10k_htt` in two halves: protocol-facing state (`eid`, versions, ops) and DMA/ring machinery (`rx_ring`, `frag_desc`, `txbuf`, pending TX).
- The inline wrappers clearly show which TX/RX ops are optional and which subsystems are pluggable per hardware/firmware combination.
