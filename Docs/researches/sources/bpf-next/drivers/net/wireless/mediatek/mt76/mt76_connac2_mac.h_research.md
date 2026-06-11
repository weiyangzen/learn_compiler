# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac2_mac.h

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac2_mac.h`
- Purpose: defines Connac2-era TX/RX descriptor fields, radiotap decode bitfields, CT metadata constants, and queue/port enums.
- Important symbols: detailed `MT_TXD*`, `MT_TXS*`, `MT_RXD*`, `MT_PRXV_*`, and `MT_CRXV_*` macros describe the hardware descriptor layout consumed by generic connac MAC code.
- Integration role: used heavily by `mt76_connac_mac.c` for TXWI construction, TX status parsing, RX rate decoding, and HE radiotap generation.
- Dependencies: pure macro/enum header; assumes Linux bitfield helpers.
- Risks: descriptor-bit definitions are effectively hardware ABI; any bad field mask shifts parsing/writing across the entire family.
- Study notes: keep this paired with `mt76_connac_mac.c`; alone it is reference material, not control flow.
