# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcn9274.h

Source group: `group-002743-6699caecb232`
Grouped report: `Docs/researches/groups/group-002743-6699caecb232_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcn9274.h`
- Purpose: declaration header for the QCN9274-family backend.
- Important symbols/configuration: exports ops, register tables for QCN9274/IPQ variants, the TCL→WBM RBM map, HAL parameter structs, and the RX-descriptor helper prototypes.
- Dependencies: includes Linux 802.11/ethernet headers plus generic/local HAL headers because the exported helpers operate on `struct ieee80211_hdr`, `struct hal_rx_desc`, and shared HAL types.
- Integration role: binds the large implementation in `hal_qcn9274.c` into the rest of ath12k, especially `hal.c`’s hardware-version map.
- Risks: this header exposes many chip-specific helpers directly, so callers can become tightly coupled to the QCN9274 compact descriptor format instead of staying behind `hal_ops`.
- Study notes: use it as a symbol map; nearly every exported function corresponds to a small decode helper in `hal_qcn9274.c`.
