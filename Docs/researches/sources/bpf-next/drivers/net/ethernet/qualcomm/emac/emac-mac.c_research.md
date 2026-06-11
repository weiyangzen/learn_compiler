# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-mac.c

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-mac.c`
- Purpose: core EMAC MAC/DMA datapath implementation: MAC register programming, ring allocation, RX/TX descriptor handling, PHY link bring-up/down, checksum/TSO setup, and queue processing.
- Important symbols: extensive register bit macros for MAC, RX/TX queue, DMA, mailbox, and descriptor handling; ring helpers like `EMAC_RRD/RFD/TPD`; major entrypoints `emac_mac_up()`, `emac_mac_down()`, `emac_mac_reset()`, `emac_mac_rx_tx_rings_alloc_all()`, `emac_mac_rx_process()`, `emac_mac_tx_buf_send()`, and multicast/hash helpers.
- Dependencies: relies on `emac-mac.h` descriptor ABI, adapter definitions in `emac.h`, SGMII callbacks in `emac-sgmii.h`, Linux PHY/NAPI/DMA/SKB APIs, and generic checksum/GSO helpers.
- Integration role: this is the main hardware-facing data path. Upper layers set adapter policy; this file turns it into descriptor rings, MMIO writes, and packet movement.
- Risks: RX path explicitly does not support `RRD_NOR() != 1` and logs/bails on multi-RFD frames; receive refill stops silently on allocation/DMA-map failure, which can starve the ring under memory pressure; TSO/checksum handling has hardware-specific special cases, especially IPv6 LSOv2; flow-control behavior is nuanced enough to warrant the separate ethtool private flag.
- Study notes: ring memory is allocated as one coherent DMA block then partitioned by `ring_header->used`; RX error filtering intentionally ignores the summary bit and instead masks specific error flags because of a documented hardware false-positive on fragmented UDP/TCP packets with DF set; transmit queue stop/wake thresholds are based on “enough descriptors for a worst-case skb”.
