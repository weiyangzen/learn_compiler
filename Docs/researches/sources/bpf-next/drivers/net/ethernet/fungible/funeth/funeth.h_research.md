# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth.h

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth.h`
- Purpose: main private header for the Fungible Ethernet driver, defining device-wide and per-netdev state plus shared constants and helper prototypes.
- Important symbols/config: queue/admin sizing constants (`ADMIN_*`, `SQ_DEPTH`, `CQ_DEPTH`, `RQ_DEPTH`), `struct fun_ethdev` as a `fun_dev` subclass, `struct fun_qset` for queue replacement, and `struct funeth_priv` holding netdev, queue arrays, IRQ mapping, link state, ethtool tunables, RSS config, stats DMA area, XDP, devlink port, and kTLS counters/state.
- Dependencies/integration: depends on `fun_dev.h`, netdev/devlink/XDP infrastructure, and `fun_hci.h` enums such as RSS algorithms and port capability flags; this is the shared state contract for the unseen `funeth_*` implementation files.
- Risks/study notes: mixed locking domains are evident (`state_mutex`, `seqcount_t`, RCU queue pointers, xarray IRQ storage), so concurrency review is important; RSS, stats DMA, and queue replacement are clear integration hotspots.
