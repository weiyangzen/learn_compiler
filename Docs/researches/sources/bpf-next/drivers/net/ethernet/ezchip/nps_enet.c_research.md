# Research: sources/bpf-next/drivers/net/ethernet/ezchip/nps_enet.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/ezchip/nps_enet.c`
- Purpose: EZchip NPS management Ethernet driver using register FIFOs instead of DMA, with one outstanding TX frame, NAPI for RX/TX completion, and simple MAC/filter programming.
- Important symbols: `nps_enet_is_tx_pending()` reflects the one-frame TX model; RX helpers drain/read FIFO (`nps_enet_clean_rx_fifo`, `nps_enet_read_rx_fifo`); `nps_enet_rx_handler()`/`nps_enet_tx_handler()` do completion work; hardware bring-up is split across `nps_enet_hw_reset()` and `nps_enet_hw_enable_control()`.
- Dependencies: depends on `nps_enet.h` register layout and cached config fields, platform I/O resources, OF MAC address lookup, NAPI, and standard netdev helpers.
- Integration role: probe allocates a netdev, maps the register block, installs NAPI and netdev ops, and registers the device. Open/stop request/free a single IRQ and enable/disable the hardware datapath.
- Datapath notes: RX length/error state comes from `RX_CTL`; successful RX allocates an SKB and copies words out of the FIFO, handling alignment manually. TX copies the whole frame into a TX FIFO and sets `priv->tx_skb` until completion IRQ/NAPI consumes it.
- Risks: only one TX frame can be in flight, so queue management is intentionally coarse. Interrupt re-enable includes an explicit self-reschedule path to avoid losing TX edge interrupts while masked. MAC address updates are forbidden while running. Promiscuous mode toggles only DA/MC discard bits; multicast capability is otherwise minimal.
