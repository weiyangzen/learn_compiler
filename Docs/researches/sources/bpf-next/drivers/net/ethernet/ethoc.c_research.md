# Research: sources/bpf-next/drivers/net/ethernet/ethoc.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/ethoc.c`
- Purpose: OpenCores Ethernet MAC platform driver with simple BD-based RX/TX rings, MDIO/PHY management, NAPI polling, and ethtool ring/register support.
- Important symbols/config: register and descriptor bit definitions dominate the file; module param `buffer_size` controls coherent DMA fallback allocation. Private state is in `struct ethoc`, with descriptor access abstracted by `ethoc_read_bd()`/`ethoc_write_bd()`.
- Dependencies: uses platform resources, optional dedicated buffer-memory resource or coherent DMA allocation, MDIO/PHYLIB, NAPI, and basic ethtool ops.
- Integration role: `ethoc_probe()` allocates the netdev, maps I/O and memory, sizes TX/RX descriptor counts from available buffer RAM, registers an MDIO bus, attaches to PHY, sets netdev/ethtool ops, and registers the interface.
- Datapath notes: RX copies packet data from device memory into fresh SKBs, then re-arms the descriptor with `RX_BD_EMPTY`; TX copies SKB data into device memory, marks descriptor ready, and completion is harvested in NAPI. Queue fullness is tracked by software counters instead of ownership bits alone.
- Risks: the driver is copy-based, single-queue, and uses old-style `netdev->stats` updates. RX/TX interrupt handling relies on rechecking descriptors after ACK to avoid edge-loss races. `ethoc_change_mtu()` is unimplemented. Probe/remove mixes managed resources with manual `free_netdev()`/`mdiobus_free()`/clock handling, so unwind ordering is worth studying.
