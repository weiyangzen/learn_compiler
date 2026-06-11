# Research: sources/bpf-next/fs/lockd/netns.h

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/netns.h`
- Purpose: defines per-network-namespace state for lockd.
- Important symbols: `struct lockd_net` with `nlmsvc_users`, `next_gc`, `nrhosts`, configurable `gracetime`, `tcp_port`, `udp_port`, delayed work `grace_period_end`, `lockd_manager`, and `nsm_handles`; `extern unsigned int lockd_net_id`.
- Dependencies/configuration: depends on lock-manager infrastructure and `netns/generic.h`; used by host GC, procfs operations, and likely netlink/server setup code outside this subset.
- Integration role: central state bucket keyed by network namespace, letting lockd hosts, NSM handles, and server configuration stay isolated per netns.
- Risks: fields are touched from multiple subsystems with different synchronization strategies not fully visible here.
- Study notes: this struct explains repeated `net_generic(net, lockd_net_id)` lookups across the provided lockd files.
