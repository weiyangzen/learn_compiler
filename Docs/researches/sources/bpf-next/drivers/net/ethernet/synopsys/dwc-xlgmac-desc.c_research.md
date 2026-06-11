# Research: sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-desc.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-desc.c`
Owns XLGMAC channel/ring allocation, descriptor backing memory, split-header RX page allocation, TX skb/frag DMA mapping, and desc-op vtable setup. It is the resource/mapping backbone for `dwc-xlgmac-net.c` and `dwc-xlgmac-hw.c`; visible issues include a leak if `xlgmac_init_ring()` allocates coherent descriptors and then fails to allocate `desc_data_head`, and silent partial RX initialization because `xlgmac_rx_desc_init()` breaks on map failure but still calls `hw_ops->rx_desc_init()`.
