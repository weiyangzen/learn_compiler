# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mac.h

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mac.h`
Purpose: MT7603 MAC descriptor/register bitfield definitions. It specifies RXD/RXV, TXD, TXS field masks, packet types, header formats, and rate encodings used by `dma.c`, `mac.c`, and MCU/channel code.

Integration role: forms the binary-layout contract for DMA descriptors and tx status reports. Study note: nearly every datapath decode/encode path depends on these masks being exact; review alongside `mt7603_mac_fill_rx` and `mt7603_mac_write_txwi`.
