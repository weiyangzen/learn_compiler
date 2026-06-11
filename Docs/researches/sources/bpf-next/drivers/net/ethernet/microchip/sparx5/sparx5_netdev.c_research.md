# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_netdev.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_netdev.c`
- Purpose: netdevice-facing glue for Sparx5 ports, covering IFH construction helpers, `ndo_*` handlers, netdev creation/registration, MAC address updates, and timestamp ioctl plumbing.
- Important symbols: `__ifh_encode_bitfield()` writes arbitrary IFH bit ranges into a 36-byte header; `sparx5_set_port_ifh*()` populate injection metadata; `sparx5_port_netdev_ops` exposes open/stop/xmit/TC/PTP hooks.
- Dependencies: phylink APIs, PHY power/reset helpers, MAC table helpers (`sparx5_mact_forget/learn`), port TX path `sparx5_port_xmit_impl`, ethtool ops, and TC/PTP entry points from other driver files.
- Integration role: creates one `struct net_device` per hardware port via `sparx5_create_netdev()`, then registers/unregisters them during device lifetime; this is the public Linux netdev surface for the switch ports.
- Risks: IFH encoding is manual and position-sensitive; open/stop paths must keep phylink and SerDes power sequencing consistent; destroy path stops ports under RTNL and only tears down phylink, not the netdev allocation itself.
- Study notes: IFH field widths differ between Sparx5 and lan969x paths (`is_sparx5()` branches); parent-ID is derived from `base_mac`; multicast sync is skipped for bridged ports.
