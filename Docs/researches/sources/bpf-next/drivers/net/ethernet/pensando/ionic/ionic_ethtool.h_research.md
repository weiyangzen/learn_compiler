# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_ethtool.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_ethtool.h`
Purpose: one-function declaration header for binding ethtool ops.

Important symbols/configuration: `ionic_ethtool_set_ops(struct net_device *netdev)`.

Dependencies: netdevice and the implementation file.

Integration role: allows the LIF/netdev setup code in unseen files to install the ethtool operations without including the full implementation.

Risks: none visible.

Study notes: the thin interface suggests all ethtool functionality is encapsulated behind one setup call.
