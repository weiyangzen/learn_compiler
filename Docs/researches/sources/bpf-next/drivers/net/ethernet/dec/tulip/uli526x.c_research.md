# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/uli526x.c

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/uli526x.c`
- Purpose: standalone driver for ULi M5261/M5263 fast Ethernet chips, not the Tulip core but clearly Tulip-inspired in register layout and MDIO/SROM handling.
- Important symbols: `struct uli526x_board_info`, `struct tx_desc`, `struct rx_desc`, `uli526x_init_one()`, `uli526x_open()`, `uli526x_init()`, `uli526x_interrupt()`, `uli526x_timer()`, PHY accessors via CR9/CR10, and module params `debug`, `mode`, `cr6set`.
- Dependencies/integration: self-contained PCI/netdev driver with its own rings, timer, ethtool ops, PM hooks, and MDIO/SROM bit-banging. It does not use `tulip_private` or Tulip core logic.
- Risks: old-style interrupt/timer driver with no NAPI, heavy reliance on coherent bounce buffers, handwritten PHY/SROM serial protocols, and timer-driven “dynamic reset” recovery. A visible correctness risk is `uli526x_set_filter_mode()`: the `IFF_ALLMULTI` path updates `db->cr6_data` but does not call `update_cr6()`, so hardware state may not change immediately.
- Study notes: the control flow is probe -> coherent buffer allocation -> `uli526x_init()` -> IRQ/timer runtime. The PHY abstraction (`db->phy.read/write`) is the main split between M5261 and M5263.
