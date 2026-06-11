# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_port.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_port.c`
- Purpose: common port abstraction helpers. It resolves `struct nfp_port` from either a vNIC or representor netdev, exposes parent-ID and phys-port-name lookups, delegates TC setup to the app, prevents disabling HW TC with active offloads, handles lazy ETH-table refresh, and toggles physical port configured state.
- Integration/risk/study notes: depends on both netdev families (`nfp_net` and `nfp_repr`), ETH table state, and app callbacks. The important study point is the lazy refresh path via `NFP_PORT_CHANGED`, because many ethtool and port operations implicitly refresh physical-port state before answering.
