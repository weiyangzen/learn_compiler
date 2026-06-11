# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_tx.c

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_tx.c`
- Purpose: small TX datapath utility layer for encapsulation choice, TID/encryption mapping, descriptor allocation, payload alignment, and final TX buffer release.
- Important symbols:
  - `ath12k_dp_tx_get_encap_type()`: chooses raw/native-wifi/ethernet based on driver flag and `IEEE80211_TX_CTL_HW_80211_ENCAP`.
  - `ath12k_dp_tx_encap_nwifi()`: strips QoS control field for native-wifi encapsulation.
  - `ath12k_dp_tx_get_tid()`: derives REO TID from skb priority/header and HW-encap flag.
  - `ath12k_dp_tx_align_payload()`: realigns skb data against `hw_params->iova_mask`, possibly reallocating headroom.
  - `ath12k_dp_tx_free_txbuf()`: DMA-unmaps payload/ext-desc and returns skb to mac80211.
- Dependencies: `core.h`, `hw.h`, peer/mac/debug headers, mac80211 skb metadata, DMA APIs.
- Integration role: helper layer used by the broader TX path to prepare SKBs and free them safely after completion.
- Risks:
  - payload realignment mutates or replaces the skb, so callers must honor `*pskb` updates;
  - `ath12k_dp_tx_encap_nwifi()` uses `memmove` over header bytes and assumes QoS-data format;
  - TX free path depends on `skb_cb` DMA addresses being fully populated by earlier stages.
- Study notes: this file is utility-heavy; the main transmit scheduling/ring submission logic is elsewhere.
