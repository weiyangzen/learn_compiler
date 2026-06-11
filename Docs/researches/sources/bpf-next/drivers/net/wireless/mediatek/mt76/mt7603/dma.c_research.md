# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/dma.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/dma.c`
Purpose: MT7603 DMA queue setup and RX/TX completion integration. It maps WMM queues, initializes RX/TX/MCU/beacon/CAB rings, handles MCU-vs-data RX packet dispatch, loopbacks PS-buffered frames, and drives TX cleanup NAPI.

Important symbols/configuration: `mt7603_queue_rx_skb`, `mt7603_dma_init`, `mt7603_dma_cleanup`, `mt7603_poll_tx`, `mt7603_init_rx_queue`, `mt7603_rx_loopback_skb`. Dependencies: generic DMA helpers (`mt76_dma_attach`, `mt76_init_*queue`, `mt76_queue_*`), RX parser `mt7603_mac_fill_rx`, MCU response handling.

Risks/study notes: RX dispatch hinges on descriptor packet types (`PKT_TYPE_*`); malformed descriptors fall through to free. Loopback PS buffering rewrites queue/QoS info from TXD content, so TX descriptor correctness is security- and correctness-relevant for power-save behavior.
