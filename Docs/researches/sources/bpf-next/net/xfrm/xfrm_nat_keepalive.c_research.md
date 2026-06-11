# Research: sources/bpf-next/net/xfrm/xfrm_nat_keepalive.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_nat_keepalive.c`
- Purpose: sends periodic UDP NAT-T keepalive packets (`0xFF`) for XFRM states with configured keepalive intervals.
- Important symbols: `struct nat_keepalive`; per-CPU raw UDP control sockets; `nat_keepalive_send_ipv4` / `nat_keepalive_send_ipv6`; delayed work `nat_keepalive_work`; per-state evaluator `nat_keepalive_work_single`; exported lifecycle `xfrm_nat_keepalive_init`, `xfrm_nat_keepalive_fini`, `xfrm_nat_keepalive_state_updated`.
- Dependencies: uses IPv4/IPv6 routing/xmit helpers, per-net delayed work, `xfrm_state_walk`, and state fields `nat_keepalive_interval`, `nat_keepalive_expiration`, `lastused`.
- Integration role: background maintenance facility tied into the broader XFRM net namespace state store; when a state is updated, work is scheduled to decide next send time.
- Risks: time calculations use `time64_t` seconds plus per-state locking, so stale `lastused` or interval handling directly affects wire traffic; per-CPU sockets temporarily swap their associated net namespace with `sock_net_set`, which is subtle.
- Study notes: this is not a general keepalive transport layer; it is narrowly for NAT-T ESP states and only emits the single-byte payload expected by NAT keepalive peers.
