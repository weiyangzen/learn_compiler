# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/base.h

Source group: `group-002858-7d9cb47c08cc`
Grouped report: `Docs/researches/groups/group-002858-7d9cb47c08cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/base.h`
- Purpose: public header for the `rtlwifi` base layer, exporting shared constants, peer/vendor IDs, TX descriptor helper macros, and function prototypes implemented in `base.c`.
- Important symbols: `enum ap_peer`, TX sizing constants like `RTL_TX_HEADER_SIZE`, bit-rate constants for HT/VHT caps, `SET_TX_DESC_SPE_RPT`, `SET_TX_DESC_SW_DEFINE`, and the prototype surface for init, AMPDU, C2H, rate mapping, special-packet detection, SMPS, scan backup, and peer recognition.
- Dependencies: assumes `rtl_priv`, `rtl_tcb_desc`, `rtlwifi_tx_info`, `wireless_mode`, and mac80211 types from other rtlwifi headers.
- Integration role: this is the stable interface used by the rest of `rtlwifi` to call common logic and manipulate common TX descriptor fields.
- Risks: descriptor write macros directly patch little-endian words in raw descriptor memory, so misuse is easy and type safety is minimal.
- Study notes: pair this header with `base.c`; the exported prototypes cleanly outline what the common layer owns.
