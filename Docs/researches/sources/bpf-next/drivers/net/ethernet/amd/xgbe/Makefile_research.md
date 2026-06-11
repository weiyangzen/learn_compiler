# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/Makefile

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/Makefile`
Build manifest for the `amd-xgbe` driver aggregate, listing core objects plus optional PCI/DCB/debugfs pieces. Study note: the split suggests a larger subsystem with transport, descriptors, MDIO/PHY, timestamp/PTP, I2C, and self-test components, but only the composition is visible here.
