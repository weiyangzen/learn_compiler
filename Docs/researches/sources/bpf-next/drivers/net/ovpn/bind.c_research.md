# Research: sources/bpf-next/drivers/net/ovpn/bind.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/bind.c`
Implements allocation and replacement of peer transport bindings. `ovpn_bind_from_sockaddr()` copies an IPv4/IPv6 remote sockaddr into a newly allocated `ovpn_bind`, and `ovpn_bind_reset()` RCU-replaces `peer->bind` under `peer->lock`. Dependencies are socket address types, `ovpn_peer`, and RCU pointer replacement. Risks/study notes: unsupported families return `ERR_PTR(-EAFNOSUPPORT)` rather than `NULL`; binding replacement requires the peer lock and uses `kfree_rcu` for deferred cleanup.
