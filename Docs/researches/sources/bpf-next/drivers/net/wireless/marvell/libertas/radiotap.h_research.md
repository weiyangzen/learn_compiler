# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/radiotap.h

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/radiotap.h`
- Purpose: defines compact radiotap headers used by Libertas monitor-mode RX/TX paths.
- Key symbols: `tx_radiotap_hdr`, `rx_radiotap_hdr`, `TX_RADIOTAP_PRESENT`, `RX_RADIOTAP_PRESENT`, and local IEEE 802.11 frame-control masks.
- Dependencies/integration: used by `rx.c` and `tx.c` when the interface type is `NL80211_IFTYPE_MONITOR`.
- Risks/study notes: structs are `__packed` and assumed to match skb layout exactly; present masks only advertise a small subset of radiotap fields, so monitor-mode tooling should not expect richer metadata.
