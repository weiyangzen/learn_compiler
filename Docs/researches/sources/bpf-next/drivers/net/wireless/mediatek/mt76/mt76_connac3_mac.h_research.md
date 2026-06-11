# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac3_mac.h

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac3_mac.h`
- Purpose: declares Connac3 descriptor/bitfield macros and enums for TX/RX/TXS/radiotap decoding.
- Important symbols: defines newer RXD layout differences (`MT_RXD1_NORMAL_WLAN_IDX`, multi-bit band index, shifted HT control/QoS fields), HE/EHT CRXV fields, and updated TXD/TXS layouts.
- Integration role: consumed by `mt76_connac3_mac.c` and presumably newer Connac3 driver implementations outside this prompt.
- Dependencies: macro-only hardware ABI header.
- Risks: field names overlap conceptually with Connac2 but not always in bit position; mixing headers or assuming identical layouts would break parsing.
- Study notes: compare against `mt76_connac2_mac.h` to understand how descriptor formats evolved across hardware generations.
