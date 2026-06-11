# Research: sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_define.h

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_define.h`
Central ABI header for the Sunplus dual-port switch MAC: interrupt bits, register field masks, descriptor counts/layout, and the core runtime structs `spl2sw_mac_desc`, `spl2sw_skb_info`, `spl2sw_common`, and `spl2sw_mac`. It ties the driver to Linux netdev/PHY/DMA types and encodes the whole ring contract; study the ownership bits and fixed queue sizes first, and note the visible 32-bit DMA/address assumption (`u32 mapping`, 32-bit descriptor addresses).
