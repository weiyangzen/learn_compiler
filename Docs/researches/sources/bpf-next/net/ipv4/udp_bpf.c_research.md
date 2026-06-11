# Research: sources/bpf-next/net/ipv4/udp_bpf.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/udp_bpf.c`
- Purpose and role: swaps UDP sockets onto BPF-aware protocol vtables so `sk_psock`/sockmap data can participate in UDP `recvmsg`, readability, `close`, and `SIOCINQ` behavior.
- Important symbols and dependencies: `udp_bpf_recvmsg()`, `udp_bpf_ioctl()`, `udp_bpf_update_proto()`, `udp_bpf_rebuild_protos()`, `sk_psock_get/put()`, `sk_msg_recvmsg()`, `sock_replace_proto()`, base `udp_prot`, and lazily rebuilt IPv6 proto state via `udpv6_prot_saved`.
- Risks and study notes: behavior splits between normal UDP queues and psock ingress queues, so readability and byte counts intentionally diverge from plain UDP; IPv6 proto rebuild is concurrency-sensitive and guarded by `smp_load/store` plus spinlock; study this alongside `udp_prot.psock_update_sk_prot` in `udp.c`.
