# Research: sources/bpf-next/include/linux/mdio.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mdio.h`
This is the main generic MDIO core header for non-PHY and PHY-adjacent devices. It defines `struct mdio_device`, `mdio_driver_common`, `mdio_driver`, `mdio_if_info`, registration helpers, raw and locked bus accessors (`mdiobus_*`, `__mdiobus_*`, C45 variants), device convenience wrappers, and a large set of inline translation helpers between MDIO register bits and ethtool/linkmode representations.
Dependencies are broad: UAPI MDIO constants, bitfields, module tables, GPIO/reset control, netdevice/ethtool types, and PHY bus infrastructure. Integration role is foundational across Ethernet; study notes: separate the bus/device model from the ethtool conversion helpers, then the accessor layers; major risks are lock nesting (`MDIO_MUTEX_*`), Clause 22 vs Clause 45 addressing confusion, and using helper conversions that only cover certain subsets of standard bits.
