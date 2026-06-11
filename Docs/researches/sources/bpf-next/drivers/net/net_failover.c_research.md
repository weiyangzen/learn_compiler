# Research: sources/bpf-next/drivers/net/net_failover.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/net_failover.c`
- Purpose: failover master netdevice for paravirtual networking. It fronts one standby device and optionally one direct-attached VF primary device, routing TX/RX and presenting a single netdev to the stack.
- Important symbols: `net_failover_start_xmit()` prefers primary then standby if carrier/running; `net_failover_handle_frame()` rewrites incoming skb ownership to the failover master and suppresses standby RX when a primary exists; `net_failover_get_stats()` folds lower-device counters into persistent failover stats while tolerating 32-bit counters and resets; `net_failover_slave_register/unregister()` synchronize MTU, unicast/multicast filters, VLANs, features, lower-state notifications, and failover bookkeeping; `net_failover_create()` allocates/registers the master and registers failover ops.
- Dependencies: generic failover core (`failover_register`, slave notifier hooks), netdevice/VLAN/ethtool APIs, RCU and RTNL, qdisc queue mapping helpers, PCI check for VF primaries.
- Integration role: provides the “3-netdev model” used by paravirtual drivers to survive VF unplug/live migration by switching datapath between a standby virtio-like device and a VF.
- Risks: slave role is inferred from parent-device equality, which is a strong topology assumption; MTU/VLAN sync has rollback logic but multi-step registration is complex; stats folding keeps deltas across lower-device resets and can still lose fidelity if drivers behave unusually.
- Study notes: focus on slave lifecycle callbacks and feature recomputation. The RX handler behavior is subtle: standby frames are ignored once a primary exists.
