# Research: sources/bpf-next/net/netfilter/nft_socket.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_socket.c`
- Purpose: implements the `socket` expression, exposing socket-derived properties such as transparent flag, mark, wildcard bind, and cgroup v2 ancestor id.
- Important symbols: `struct nft_socket`, `nft_socket_eval()`, `nft_socket_do_lookup()`, `nft_socket_wildcard()`, optional `nft_sock_get_eval_cgroupv2()`, `nft_socket_init()/dump()/validate()`, `nft_socket_type`.
- Dependencies/integration: depends on `skb->sk` or slow socket lookup helpers `nf_sk_lookup_slow_v4/v6`, register store parsing, inet/IPv6 socket state, and optional `CONFIG_SOCK_CGROUP_DATA`.
- Risks: only IPv4/IPv6/inet families and PREROUTING/LOCAL_IN/LOCAL_OUT hooks are supported; non-full sockets cannot serve mark/wildcard/cgroup data; cgroup level handling adds the user-requested level to the runtime subtree root level and can reject deep hierarchies.
- Study notes: eval prefers `skb->sk` if it belongs to the same net namespace, otherwise falls back to slow lookup and later drops the extra reference with `sock_gen_put()`. The cgroup key stores the user level separately from the effective absolute level for dump symmetry.
