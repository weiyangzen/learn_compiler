# Research: sources/bpf-next/drivers/net/ovpn/bind.h

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/bind.h`
Defines the transport binding ABI for peers: `union ovpn_sockaddr`, `struct ovpn_bind`, and inline source-address matching with `ovpn_bind_skb_src_match()`. The match helper inspects skb protocol, IP source, and UDP source port for IPv4/IPv6, returning false on protocol/family mismatch. It depends on IP/IPv6/UDP skb header accessors and is used by peer/socket code to validate remote endpoint continuity. Study notes: only UDP source matching is encoded here; the `local` union tracks chosen local endpoint separately from the remote sockaddr.
