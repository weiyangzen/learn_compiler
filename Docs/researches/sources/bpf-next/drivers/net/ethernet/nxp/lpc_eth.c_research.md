# Research: sources/bpf-next/drivers/net/ethernet/nxp/lpc_eth.c

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/nxp/lpc_eth.c`
- Purpose: platform Ethernet MAC driver for NXP LPC32xx-class hardware, exposing a `net_device`, MDIO bus, PHY attachment, NAPI RX/TX completion, suspend/resume, and basic ethtool hooks.
- Important symbols/configuration: large register/bitfield map for LPC ENET MAC; fixed ring sizing `ENET_RX_DESC=48`, `ENET_TX_DESC=16`, `ENET_MAXF_SIZE=1536`, `NAPI_WEIGHT=16`; `struct netdata_local` holds MMIO base, coherent/IRAM DMA arena, descriptor pointers, PHY/MII state, and link settings.
- Data path/integration: `lpc_eth_drv_probe()` maps MMIO, allocates coherent or IRAM-backed descriptor/buffer memory, reads or synthesizes MAC address, registers the netdev, then initializes the MDIO bus via `lpc_mii_init()`. `lpc_eth_open()` resets/init hardware and starts PHY+NAPI; TX copies skb payloads into preallocated DMA buffers in `lpc_eth_hard_start_xmit()`, RX copies from DMA buffers into fresh skbs in `__lpc_handle_recv()`.
- PHY/deps: relies on OF properties `phy-mode`, `phy-handle`, optional `use-iram`; uses phylib/mdiobus, `lpc32xx_set_phy_interface_mode()`, and optional IRAM helpers from `linux/soc/nxp/lpc32xx-misc.h`.
- Risks: no scatter-gather or zero-copy; TX/RX are memcpy-based. `__lpc_eth_init()` clears RX enable with `tmp &= ~LPC_COMMAND_RXENABLE | LPC_COMMAND_TXENABLE`, which depends on operator precedence and is easy to misread. RX allocates skbs per packet in poll path, so memory pressure directly drops frames. Interrupt handler disables all enabled IRQs and punts everything to NAPI, so stuck NAPI completion would stall traffic.
- Study notes: follow `__lpc_txrx_desc_setup()` for memory layout, `lpc_handle_link_change()` for how PHY updates MAC duplex/speed, and probe/remove suspend/resume for lifetime rules around clocks, DMA memory, and PHY state.
