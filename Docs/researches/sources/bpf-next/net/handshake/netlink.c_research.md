# Research: sources/bpf-next/net/handshake/netlink.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/netlink.c`
- Purpose: runtime generic-netlink handling, per-net namespace setup, notification multicast, and module init/exit for the handshake service.
- Important symbols: `handshake_genl_notify()`, `handshake_genl_put()`, `handshake_nl_accept_doit()`, `handshake_nl_done_doit()`, `handshake_pernet()`, `handshake_init()/exit()`.
- Dependencies/integration: depends on the generated family in `genl.c`, request lifecycle helpers from `request.c`, per-net registration, and tracepoints.
- Risks/study notes: `handshake_nl_accept_doit()` converts a pending request into a published userspace fd and forces completion with `-EIO` on handoff failure. `handshake_net_exit()` attempts to drain pending requests, but the visible code splices `requests` into `hn->hn_requests`, which looks directionally suspicious and is worth checking against intended `list_splice_init()` usage.
