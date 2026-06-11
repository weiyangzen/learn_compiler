# Research: sources/bpf-next/net/ipv4/ping.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/ping.c`
- Purpose: implementation of IPv4/IPv6 “ping sockets” backed by ICMP Echo/Extended Echo rather than UDP/TCP ports.
- Important symbols: `ping_table` global hash and `ping_get_port()/ping_unhash()` manage Echo identifier allocation; `ping_lookup()` matches inbound packets by identifier, bound address, family, and device; `ping_init_sock()` enforces `ping_group_range`; `ping_bind()`/`ping_check_bind_addr()` implement privileged bind rules; `ping_err()` routes ICMP/ICMPv6 errors to sockets; `ping_v4_sendmsg()` constructs Echo requests; `ping_recvmsg()` returns raw received ICMP payload plus address/cmsg data; `ping_rcv()` demuxes received Echo replies/requests into the socket queue.
- Dependencies/configuration: depends on ICMP/ICMPv6 support, BPF cgroup connect hook, per-net `ping_group_range`, IPv4 routing/output helpers, and optional procfs registration for `/proc/net/icmp`.
- Integration role: provides the `PING` protocol implementation (`struct proto ping_prot`) used by ping sockets and exports helper hooks used by ICMP receive/error paths.
- Risks: identifier allocation uses a single global hash with spinlock; reuse semantics are intentionally odd and noted in comments; family-specific bind/address rules differ; send path assumes user-supplied ICMP header shape is valid after `ping_common_sendmsg()`.
- Study notes: unlike raw sockets, ping sockets hard-code allowed ICMP types and map the ICMP Echo ID to `inet_num`. The permission model is centered on group-range checks, not capability checks in this file.
