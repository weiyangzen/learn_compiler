# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_netdev.h

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_netdev.h`
- Purpose: shared netdevice-private state definition and function declarations for the fbnic datapath/control plane.
- Important symbols/config: `struct fbnic_net` holds queue/ring pointers, NAPI vectors, phylink/PCS state, RSS tables/keys, time conversion cache, hwtstamp config, queue counts, and aggregate software stats.
- Dependencies/integration: includes CSR/RPC/TXRX headers because the private struct embeds those concepts directly; exported prototypes connect PCI, phylink, PTP, RX-mode, and datapath modules.
- Risks/study notes: `aui`/`fec` and `tx_pause` are cached policy/current-state values used across phylink and queue configuration, so stale updates would affect both link and drop-mode behavior.
