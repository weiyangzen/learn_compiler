# Research: sources/bpf-next/net/sctp/ipv6.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/ipv6.c`
Purpose: IPv6-specific SCTP AF/PF implementation, IPv6 transmit/routing/error handling, address conversion/validation, socket registration, and inet6 notifier integration.

- Registration objects are `sctp_af_inet6`, `sctp_pf_inet6`, `sctpv6_protocol`, and the two `inet_protosw` entries for `SOCK_SEQPACKET` and `SOCK_STREAM`.
- `sctp_v6_xmit()` sends native SCTP over IPv6 or UDP-encapsulated SCTP when `encap_port`/`udp_port` are set; it sets ECN state, PMTUD behavior, and GSO UDP tunnel checksum flags as needed.
- `sctp_v6_get_dst()` is the major routing helper. It builds a `flowi6`, performs route lookup, validates returned source addresses against the association bind-address list, and falls back to scanning bound IPv6 source addresses for the best usable route.
- Error handling mirrors IPv4: `sctp_v6_err_handle()`, `sctp_v6_err()`, and `sctp_udp_v6_err()` translate ICMPv6 into PMTU updates, proto-unreachable abort semantics, redirects, and user-visible socket errors.
- Address helpers cover skb/socket/parameter conversion (`sctp_v6_from_skb`, `sctp_v6_from_sk`, `sctp_v6_from_addr_param`, `sctp_v6_to_addr_param`, `sctp_v6_to_sk_*`), comparison with v4-mapped-v6 support (`__sctp_v6_cmp_addr`, `sctp_v6_cmp_addr`), scope classification, availability checks, and user-space formatting with optional v4 mapping.
- `sctp_inet6addr_event()` maintains the per-net local IPv6 SCTP address list and queues ASCONF management events.
- Dependencies: IPv6 routing/options/flowlabel APIs, UDP tunnel APIs, inet6 socket ops, notifier chains, RCU, and SCTP generic PF/AF registration.
- Risks: link-local scope handling is delicate (`sin6_scope_id` is compared/propagated in multiple places); v4-mapped-v6 behavior depends on `ipv6_only_sock`; route selection has several fallback branches and releases dsts manually.
- Study notes: compare this with IPv4 in `protocol.c`; the PF/AF tables are parallel, but IPv6 adds source-address selection complexity and v4-mapped-v6 normalization.
