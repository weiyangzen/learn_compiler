# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_common.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_common.c`
- Purpose: common runtime logic for PF/VF netdevs: firmware BAR reconfiguration, IRQ/NAPI/vector setup, open/close, ring reconfiguration, feature toggles, RSS/IRQ moderation, XDP setup, multicast/VLAN mailbox operations, flow-steering programming, stats collection, and base netdev ops.
- Important symbols/config: reconfig state machine (`nfp_net_reconfig_*`, timer, posted vs sync updates), device lifecycle (`nfp_net_alloc/init/clean/free`, `nfp_net_set_config_and_enable()`, `nfp_net_clear_config_and_disable()`), feature/MTU/XDP paths, `nfp_nfd3_netdev_ops` and `nfp_nfdk_netdev_ops`, and helpers for TLS TX fallback, RSS key/table programming, queue/vector assignment, and flow-steering mailbox packing.
- Integration/risk notes: this file is the operational core above the datapath-specific `dp_ops`, consuming TLV caps, app callbacks, port APIs, XDP/XSK, TLS/IPsec, and firmware mailbox semantics. Biggest study risks are asynchronous reconfiguration concurrency, error recovery during live ring swaps, control-bit/capability interactions, and the split between common netdev ops and datapath-version-specific `xmit/poll/ctrl_poll`.
