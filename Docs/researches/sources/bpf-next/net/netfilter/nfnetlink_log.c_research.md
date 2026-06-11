# Research: sources/bpf-next/net/netfilter/nfnetlink_log.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nfnetlink_log.c`
Implements nfnetlink packet logging (`NFULNL`) as an `nf_logger`. Per-net `nfulnl_instance` objects hold queue/buffer/timer/config state keyed by group number; `nfulnl_log_packet()` batches log records into multipart netlink skbs, optionally includes payload, conntrack, bridge VLAN/L2, UID/GID, timestamps, and sequence counters, and flushes on threshold or timer. Integration spans `NFNL_SUBSYS_ULOG`, notifier-based instance teardown on netlink socket release, `/proc/net/netfilter/nfnetlink_log`, and `nf_log_bind_pf`; risks/study notes: ownership is per portid, buffering is size-sensitive, and configuration may autoload conntrack netlink support for `NFULNL_CFG_F_CONNTRACK`.
