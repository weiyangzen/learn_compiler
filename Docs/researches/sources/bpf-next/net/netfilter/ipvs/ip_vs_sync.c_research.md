# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_sync.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_sync.c`
Implements IPVS master/backup connection-state synchronization over multicast UDP, supporting legacy v0 and richer v1 message formats with IPv6, fwmark, timeout, sequence, and persistence-engine metadata. Major components are sync message layouts (`ip_vs_sync_mesg*`, `ip_vs_sync_v4/v6`), per-thread send buffers/queues, sync eligibility logic (`ip_vs_sync_conn_needed`), serialization (`ip_vs_sync_conn` / `_v0`), deserialization (`ip_vs_process_message*`, `ip_vs_proc_sync_conn`, `ip_vs_proc_conn`), multicast socket setup, and master/backup kthreads. Dependencies span nearly all IPVS subsystems: conn tables, protocol state, persistence engines, netns config/sysctls, sockets, netdevices, RCU, and timers/workqueues. Risks are correspondingly high: wire-format compatibility, buffer sizing/alignment, thread-stop races, multicast interface assumptions, and subtle state-replay behavior when backup nodes recreate or update existing connections.
