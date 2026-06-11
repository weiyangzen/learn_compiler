# Research: sources/bpf-next/include/net/ping.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/ping.h`
- Purpose: internal API for ICMP/ICMPv6 “ping sockets”.
- Important symbols: ping hash table sizing, `struct pingv6_ops` compatibility shim, `struct ping_iter_state`, `struct pingfakehdr`, and prototypes for bind/send/recv/error/procfs lifecycle.
- Dependencies: ICMP, per-net hash helpers, optional IPv6 module hooks, seq/procfs support.
- Integration role: supports kernel-managed datagram-style ping sockets while abstracting optional IPv6 support through function pointers.
- Risks/study notes: `pingv6_ops` is explicitly a compatibility indirection for modular IPv6; proc iteration state is separate from normal socket tables.
