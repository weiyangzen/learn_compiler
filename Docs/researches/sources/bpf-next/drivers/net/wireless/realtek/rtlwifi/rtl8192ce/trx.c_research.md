# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/trx.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/trx.c`
- Purpose: PCIe-side RX/TX descriptor handling for RTL8192CE, including PHY-status decoding, RX status translation into `ieee80211_rx_status`, TX descriptor population, generic descriptor accessors, and TX polling.
- Important symbols: `_rtl92ce_query_rxphystatus()` computes RSSI/EVM/CCK signal quality; `rtl92ce_rx_query_desc()` parses RX descriptors and fixes `RX_FLAG_DECRYPTED` semantics for protected robust management frames; `rtl92ce_tx_fill_desc()` maps `rtl_tcb_desc` and station state into hardware TX fields; `rtl92ce_set_desc()/rtl92ce_get_desc()` are the generic descriptor field interface.
- Dependencies: pulls shared rtlwifi helpers from `wifi.h/base.h/stats.h`, PCIe support from `pci.h`, register/descriptor bit helpers from local `reg.h/def.h/phy.h/trx.h`, and mac80211 frame helpers throughout.
- Integration role: this is the concrete CE transport layer wired to the rest of rtlwifi; RX path feeds signal metadata into `rtl_process_phyinfo()`, while TX path bridges mac80211 TX info, per-station bandwidth/AMPDU state, crypto key type, and DMA mapping into hardware-owned descriptors.
- Risks: many hardware-tuned constants and signal-strength remaps are opaque; DMA mapping error just returns with no cleanup path here; `rtl92ce_is_tx_desc_closed()` ignores its `index` parameter and inspects `ring->idx`, which is surprising and worth checking against callers; several descriptor fields are only written on first segment, so fragment handling correctness depends on outside invariants.
- Study notes: compare this file with `rtl8192cu/trx.c` to separate transport-specific logic from shared 8192C MAC/PHY handling; the robust-mgmt decrypt fix is a notable mac80211 contract edge case.
