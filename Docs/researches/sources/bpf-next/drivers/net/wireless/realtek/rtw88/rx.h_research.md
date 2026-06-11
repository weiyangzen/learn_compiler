# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rx.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rx.h`
- Purpose: RX descriptor layout and public RX helper declarations.
- Important symbols: `enum rtw_rx_desc_enc`, packed `struct rtw_rx_desc`, bitfield macros for words `w0`..`w5`, and inline `rtw_update_rx_freq_for_invalid()`.
- Dependencies: Linux bitfield helpers and the shared device/stat types referenced by function prototypes.
- Integration role: gives all HCIs/common RX code a single descriptor ABI.
- Risks/study notes: descriptor parsing assumes these masks match firmware/hardware exactly; the inline invalid-channel fix only runs when `pkt_stat->channel_invalid` is set upstream.
