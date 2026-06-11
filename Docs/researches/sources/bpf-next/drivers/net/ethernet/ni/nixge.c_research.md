# Research: sources/bpf-next/drivers/net/ethernet/ni/nixge.c

Source group: `group-002608-483da8aa2e9f`
Grouped report: `Docs/researches/groups/group-002608-483da8aa2e9f_research.md`

## `sources/bpf-next/drivers/net/ethernet/ni/nixge.c`
- Purpose: platform `net_device` driver for National Instruments XGE MAC variants (`ni,xge-enet-2.00` / `3.00`) using AXI DMA rings, optional MDIO bus, PHYLIB link management, ethtool coalescing/LED identify, and NVMEM-backed MAC address loading.
- Important symbols/config: `struct nixge_priv` is the main state container; `struct nixge_hw_dma_bd` models HW DMA descriptors; `TX_BD_NUM=64`, `RX_BD_NUM=128`; jumbo support is fixed around `NIXGE_MAX_JUMBO_FRAME_SIZE`; v2/v3 resource mapping differs in `nixge_of_get_resources()`.
- Data path/integration: `nixge_probe()` allocates Ethernet device, maps registers/IRQs, optionally registers MDIO child bus, resolves `phy-mode` and `phy-handle`, then `register_netdev()`. Runtime path is `ndo_open`/`ndo_stop`, `nixge_start_xmit()` for SG TX, RX IRQ -> NAPI -> `nixge_recv()`, and tasklet-based DMA error recovery.
- Dependencies: Linux platform bus, OF/PHYLIB/MDIO/NVMEM/ethtool/NAPI APIs, DMA coherent allocations for BD rings, streaming DMA mappings for skb payloads.
- Risks: RX refill error path is weak (`dma_mapping_error()` in `nixge_recv()` only logs and keeps going); TX fragment mapping unwind is partial and easy to get wrong; RX descriptors always allocate jumbo-sized buffers, which is simple but memory-heavy; reset/error recovery reuses descriptor memory in-place and depends on strict DMA state assumptions.
- Study notes: MAC programming is split into `NIXGE_REG_MAC_LSB/MSB`; MDIO supports both Clause 22 and Clause 45 through controller registers; coalescing is software-configurable only while interface is down; fixed-link DT handling is explicit in probe/remove.
