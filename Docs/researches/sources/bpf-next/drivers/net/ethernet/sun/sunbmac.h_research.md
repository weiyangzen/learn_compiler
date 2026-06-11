# Research: sources/bpf-next/drivers/net/ethernet/sun/sunbmac.h

Source group: `group-002661-237a004d3eb5`
Grouped report: `Docs/researches/groups/group-002661-237a004d3eb5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sunbmac.h`
- Purpose: this header defines the Sun BigMAC/QEC register map, descriptor formats, ring geometry, transceiver bit-banging constants, and the driver-private `struct bigmac`.
- Important symbols/configuration: `GLOB_*` covers QEC global control/status and memory partitioning, `CREG_*` covers the per-channel QEC registers, and `BMAC_*`/`BIGMAC_*` cover MAC core registers and bit definitions. The transceiver management interface is described by `TCVR_*` and `MGMT_PAL_*`.
- DMA/ring ABI: RX and TX descriptors are 32-bit-address structures (`struct be_rxd`, `struct be_txd`) with ownership/length flags (`RXD_*`, `TXD_*`). `struct bmac_init_block` packs the full RX/TX descriptor rings into one DMA-coherent page. Ring navigation and fullness are encoded by `NEXT_RX`, `NEXT_TX`, and `TX_BUFFS_AVAIL`.
- Driver state: `struct bigmac` holds mapped register bases, the coherent descriptor block and DMA address, RX/TX skb arrays, ring producer/consumer indexes, transceiver state, cached PHY registers (`sw_bmsr`, `sw_bmcr`), timer state, burst-size configuration, and links back to the platform/net_device objects.
- Visible dependencies: the header expects networking/device types (`struct sk_buff`, `struct timer_list`, `struct platform_device`, `struct net_device`, `dma_addr_t`, `spinlock_t`) to already be available from including source files.
- Risks and study notes: descriptor addresses are only `u32`, so the data path assumes 32-bit DVMA addressing even though the coherent block handle is `dma_addr_t`. `big_mac_alloc_skb()` manually aligns skb data to 64 bytes before DMA; that alignment contract is part of RX correctness. Ring sizes are hardcoded to 256 and the index macros rely on power-of-two masking.
