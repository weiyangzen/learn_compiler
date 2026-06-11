# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_param.c

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_param.c`
- Purpose: module-parameter parsing and validation for descriptor counts, speed/duplex/autoneg advertisement, flow control, and checksum offload defaults.
- Important symbols/configuration: module params `TxDescriptors`, `RxDescriptors`, `Speed`, `Duplex`, `AutoNeg`, `FlowControl`, `XsumRX`, `XsumTX`; helper `struct pch_gbe_option` supports enable/range/list validation; default advertisement mask is `0x2f`.
- Integration role: `pch_gbe_check_options()` writes validated values into `adapter->tx_ring`, `adapter->rx_ring`, `hw->mac`, `hw->phy`, and `netdev->features` during probe.
- Risks: option handling is global module state, so all devices share the same parameter values. Validation logs through `netdev_dbg`, so invalid values may be silent on normal log levels.
- Study notes: `pch_gbe_check_copper_options()` encodes the driver’s policy for forced speed/duplex vs autonegotiation and is the place to inspect if advertised capabilities look surprising at runtime.
