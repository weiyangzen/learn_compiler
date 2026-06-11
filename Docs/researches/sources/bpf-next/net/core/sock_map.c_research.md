# Research: sources/bpf-next/net/core/sock_map.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/sock_map.c`
- Purpose: implements BPF `SOCKMAP` and `SOCKHASH` map types, program attachment, socket linking/unlinking, redirect helpers, and iterator support.
- Important symbols: map containers `struct bpf_stab` and `struct bpf_shtab`; alloc/free ops `sock_map_alloc`/`sock_hash_alloc`, `sock_map_free`/`sock_hash_free`; update/delete paths `sock_map_update_common`, `sock_hash_update_common`; redirect helpers `bpf_sk_redirect_map`, `bpf_msg_redirect_map`, `bpf_sk_redirect_hash`, `bpf_msg_redirect_hash`; lifecycle overrides `sock_map_unhash`, `sock_map_destroy`, `sock_map_close`; prog/link management `sock_map_prog_update`, `sock_map_link_create`, `sock_map_bpf_prog_query`.
- Configuration/state: allowed create flags are limited by `SOCK_CREATE_FLAG_MASK`; one global `sockmap_mutex` serializes prog/link attach-detach and link access; feature split between array-backed sockmap and hash-bucket sockhash.
- Dependencies: BPF map/prog/link infrastructure, `sk_psock` and parser/verdict machinery, socket locking/RCU, `sock_diag` cookie generation, iter framework, and protocol hook `psock_update_sk_prot`.
- Integration role: this file rewires socket callbacks/protocol ops so BPF can intercept stream/message traffic and redirect between sockets stored in maps.
- Risks: high complexity around mixed locking (`sockmap_mutex`, socket lock, bucket spinlocks, RCU), psock lifetime, and link removal during close/unhash; program compatibility rules are subtle (`stream_verdict` vs `skb_verdict` exclusivity, state checks, supported socket families/types).
- Study notes: study in layers: map storage mechanics, psock/prog linking, redirect helpers, then close/unhash cleanup. The cleanup paths are the most correctness-critical.
