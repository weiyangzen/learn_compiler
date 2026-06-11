# Research: sources/bpf-next/net/ipv6/inet6_hashtables.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/inet6_hashtables.c`
- Purpose: IPv6 transport hashing, established/listener lookup, reuseport selection, and ephemeral-port connect hashing.
- Important symbols: `inet6_init_ehash_secret()`, `inet6_ehashfn()`, `__inet6_lookup_established()`, `inet6_lookup_listener()`, `inet6_lookup_reuseport()`, `inet6_hash_connect()`, `__inet6_check_established()`.
- Dependencies/config: uses per-net TCP hashinfo, jhash mixing with `tcp_ipv6_hash_secret`, BPF socket lookup (`bpf_sk_lookup_run_v6`), reuseport infrastructure, l3mdev awareness, and timewait handling.
- Integration role: core lookup engine for TCP/UDP IPv6 demux and for bind/connect collision checks. Listener lookup first consults BPF redirection, then exact-address lhash2, then `in6addr_any`.
- Risks: correctness depends on RCU/refcount retry patterns in `__inet6_lookup_established()`; `compute_score()` only considers exact bound-address match and bound device, so higher-level wildcard behavior lives elsewhere; ephemeral port offset relies on secure hash state being initialized.
- Study notes: `inet6_ehashfn()` intentionally adds `lport` after hashing rather than fully mixing it, matching the comment’s historical compatibility note.
