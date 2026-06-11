# Research: sources/bpf-next/net/ipv4/af_inet.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ipv4/af_inet.c`
- Purpose: core PF_INET socket-family implementation: socket creation, bind/connect/listen/accept/release paths, proto-switch registration, IPv4 offload registration, per-net defaults, MIB setup, and family initialization.
- Important symbols: `inet_create()` selects an `inet_protosw` from `inetsw`; `inet_bind()`/`__inet_bind()` implement generic IPv4 binding with BPF hooks and capability checks; `inet_dgram_connect()` and `__inet_stream_connect()` provide generic datagram/stream connect flows; `inet_release()`, `inet_accept()`, `inet_getname()`, `inet_sendmsg()`, `inet_recvmsg()`, `inet_shutdown()` are the top-level socket ops; `inet_register_protosw()` allows protocol registration after the permanent table.
- Proto tables/ops: permanent `inetsw_array` entries map TCP stream, UDP datagram, ICMP ping datagram-like raw ops, and wildcard raw IP to `inet_stream_ops`, `inet_dgram_ops`, or `inet_sockraw_ops`.
- Dependencies: massive integration point across TCP/UDP/raw/ping, routing, XFRM, IGMP, GRO/GSO offloads, pernet infrastructure, BPF cgroup/socket hooks, procfs, memory cgroups, and protocol registration (`inet_add_protocol`, `sock_register`, `proto_register`).
- Offload role: `inet_gso_segment()`, `inet_gro_receive()`, and `inet_gro_complete()` are shared IPv4 packet offload helpers; `ipv4_offload_init()` registers UDP/TCP/IPIP offloads and the `ETH_P_IP` packet offload.
- Initialization role: `inet_init()` registers core protocols and protos, initializes ARP/IP/TCP/UDP/raw/ping/ICMP, per-net defaults, procfs, fragmentation, tunnel core, and packet receive hooks. It is the bootstrapping center of the IPv4 stack in this subset.
- Risks: this file mixes policy and plumbing, so subtle state transitions matter. Examples: autobind side effects in send/connect paths, BPF hook ordering before/after bind, socket-state transitions in `__inet_stream_connect()`, and permanent-vs-nonpermanent protocol registration semantics.
- Study notes: start with `inet_create()` and `inetsw_array` to understand dispatch, then read the generic bind/connect/send/recv helpers, then the bottom-half init code to see how PF_INET becomes operational.
