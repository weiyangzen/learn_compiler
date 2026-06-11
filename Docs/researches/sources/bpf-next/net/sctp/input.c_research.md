# Research: sources/bpf-next/net/sctp/input.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/input.c`
Purpose: ingress path for SCTP packets, association/endpoint lookup, backlog handoff, ICMP/ICMPv6-shared error lookup helpers, and hash-table management for endpoints/transports.

- `sctp_rcv()` is the main IP-layer entrypoint. It validates packet type/length, linearizes when needed, verifies CRC unless disabled/GSO, resolves AF via `ipver2af()`, rejects non-unicast addresses, looks up an association or endpoint, handles OOTB packets, runs XFRM/filter checks, chunkifies the skb, and either queues to socket backlog or pushes directly to the SCTP input queue.
- Key lookup helpers are `__sctp_rcv_lookup()`, `__sctp_rcv_lookup_harder()`, `__sctp_rcv_init_lookup()`, `__sctp_rcv_walk_lookup()`, and `__sctp_rcv_asconf_lookup()`. They implement RFC-driven fallback matching for INIT/INIT-ACK, AUTH, and ASCONF when the 4-tuple alone is insufficient.
- `sctp_backlog_rcv()` and `sctp_add_backlog()` preserve association/endpoint lifetime while skbs sit on backlog by holding either `sctp_transport` or `sctp_endpoint` refs.
- ICMP handling is split across shared helpers: `sctp_err_lookup()` validates verification tags against the encapsulated SCTP header; `sctp_icmp_frag_needed()`, `sctp_icmp_redirect()`, `sctp_icmp_proto_unreachable()`, and `sctp_v4_err_handle()` translate network errors into PMTU, redirect, abort, or soft/hard socket error behavior.
- Hash integration: endpoint hashing uses `sctp_ep_hashtable` with reuseport-aware selection; transport lookup uses an `rhltable` keyed by peer address + local port + netns (`sctp_hash_params`, `sctp_addrs_lookup_transport()`).
- Dependencies: heavy use of socket locking (`bh_lock_sock`), RCU/rhashtable APIs, XFRM, reuseport, skb helpers, SCTP state machine/data structures, and per-net SCTP stats.
- Risks: refcount discipline is subtle around backlog/relookup paths; `rcvr = asoc ? &asoc->base : &ep->base` assumes endpoint lookup succeeds when association lookup fails; “harder” lookup intentionally rejects SCTP GSO frames; ICMP processing depends on strict vtag validation and can silently drop ambiguous control traffic.
- Study notes: this file is the best map for inbound packet ownership transitions: skb -> chunk -> inqueue/backlog -> state machine. Also note the division between endpoint hash lookup and transport rhashtable lookup.
