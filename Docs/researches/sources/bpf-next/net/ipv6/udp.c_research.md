# Research: sources/bpf-next/net/ipv6/udp.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/ipv6/udp.c`
Core IPv6 UDP protocol implementation: socket init/destruct, bind/hash/rehash, receive/send paths, lookup, multicast delivery, ICMPv6 error handling, procfs exposure, and protocol registration. It is the main glue between generic UDP helpers and IPv6-specific addressing/routing/XFRM/BPF behavior.

Important symbols and configuration:
- `udpv6_prot`, `udpv6_protosw`, `udpv6_init()/udpv6_exit()` register the IPv6 UDP proto and protocol switch.
- Lookup pipeline is split across `udp6_ehashfn`, `udp_v6_get_port`, `udp_v6_rehash`, `compute_score`, `udp6_lib_lookup{1,2,4}`, and `__udp6_lib_lookup`.
- RX path centers on `udpv6_rcv`, `udpv6_queue_rcv_skb`, `udpv6_recvmsg`; TX path on `udpv6_sendmsg`, `udp_v6_send_skb`, `udp_v6_push_pending_frames`.
- Optional behavior is heavily feature-gated: `CONFIG_BASE_SMALL`, `CONFIG_NF_TPROXY_IPV6`, `CONFIG_NF_SOCKET_IPV6`, `CONFIG_PROC_FS`, `CONFIG_BPF_SYSCALL`, plus static keys `bpf_sk_lookup_enabled` and `udpv6_encap_needed_key`.

Dependencies and integration role:
- Relies on generic UDP helpers (`udp_lib_*`, `udp_sendmsg`, `udp_push_pending_frames`), IPv6 routing/output (`ip6_*`), XFRM policy checks, GRO/GSO helpers, reuseport selection, and cgroup BPF hooks.
- Integrates with tunnel/encapsulation support via `encap_rcv`, `encap_err_lookup`, `encap_err_rcv`, and GRO cleanup/enable helpers.
- Publishes `/proc/net/udp6` via `udp6_proc_init/exit`.

Risks and study notes:
- Socket lookup is performance-critical and race-aware; `lookup1` is explicitly a fallback for address-change/rehash races.
- Dual-stack behavior is subtle: multiple branches special-case v4-mapped IPv6 addresses and dispatch into IPv4 helpers.
- Checksum behavior is nuanced, especially zero-checksum acceptance for RFC 6936 tunnel cases and jumbogram handling.
- Corking and pending-frame state (`up->pending`, `up->len`) matter for send-path correctness and teardown.
