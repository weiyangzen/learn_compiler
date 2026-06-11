# Research: sources/bpf-next/net/ipv4/udp_tunnel_nic.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/udp_tunnel_nic.c`
- Purpose and role: manages NIC UDP tunnel port offload state, tracking requested tunnel ports per device, syncing them to hardware asynchronously, replaying missed ports, and exposing driver ops through `udp_tunnel_nic_ops`.
- Important symbols and dependencies: `struct udp_tunnel_nic`, per-entry flags/use counts, `udp_tunnel_nic_device_sync_*()`, add/del/replay/flush paths, notifier-based lifecycle (`NETDEV_REGISTER/UNREGISTER/UP/GOING_DOWN`), workqueue execution, and driver-provided `udp_tunnel_nic_info`.
- Risks and study notes: complex state machine around queued add/del ops, failed ops, frozen entries during replay, shared tables across devices, and `missed` overflow tracking; correctness depends on RTNL plus internal mutex ordering; best study path is register -> add/del port -> queued sync -> replay on capacity recovery.
