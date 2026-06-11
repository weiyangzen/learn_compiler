# Research: sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_desc.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_desc.c`
Implements descriptor/ring lifecycle for the Sunplus driver: coherent allocation, RX skb provisioning, TX/RX cleanup, ring flush/reset, and the contiguous DMA layout of `TX + guard + RX0 + RX1`. It depends on `spl2sw_common` state plus Linux DMA/SKB APIs; main risks are partial-init cleanup complexity, `netdev_alloc_skb(NULL, ...)` without a device, and continued reliance on 32-bit DMA mappings.
