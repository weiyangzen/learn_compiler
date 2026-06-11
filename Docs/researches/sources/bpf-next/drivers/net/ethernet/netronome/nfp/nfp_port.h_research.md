# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_port.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_port.h`
- Purpose: declares the shared port model. `struct nfp_port` unifies external physical ports and logical PF/VF vNIC ports, with type/flags, devlink port, ETH-table state, MAC-stats pointer, speed bitmap, and vNIC identity fields.
- Integration/risk/study notes: this header defines the semantic split later used everywhere: physical ports have `eth_port`/`eth_stats`, while PF/VF logical ports carry `vnic` and PCI identity. The MAC-stats offsets at the bottom are another firmware ABI surface used by ethtool and representor stats.
