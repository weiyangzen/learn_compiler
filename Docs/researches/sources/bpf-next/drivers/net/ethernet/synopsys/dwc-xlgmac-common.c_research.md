# Research: sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-common.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-common.c`
Common probe/remove and capability discovery layer for XLGMAC: default configuration, MAC address seeding, hardware feature parsing, queue-count sizing, RSS table/key initialization, feature advertisement, and final netdev registration. It depends on unseen core types/ops from `dwc-xlgmac.h`; the standout visible risk is the hard-coded static test MAC address rather than firmware/platform sourcing.
