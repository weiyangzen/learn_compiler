# Research: sources/bpf-next/net/ipv6/ila/ila_xlat.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ila/ila_xlat.c`
- Purpose: per-netns ILA translation map for IPv6 destination locator rewriting, with control-plane management over generic netlink and data-plane activation via an IPv6 prerouting netfilter hook.
- Important symbols: `struct ila_xlat_params`, `struct ila_map`, `rht_params`, `ila_add_mapping()`, `ila_del_mapping()`, `ila_xlat_addr()`, `ila_xlat_nl_*`. The rhashtable key is `xp.ip.locator_match`; collisions/same-key variants are handled by an RCU sublist ordered by `ila_order()` so interface-specific mappings outrank wildcard ones.
- Dependencies/config: relies on `ila.h` helpers such as `ila_init_saved_csum()`, `ila_update_ipv6_locator()`, `ila_a2i()`, plus netfilter, generic netlink, RCU, and per-net state `ila_net_id`. Hook registration is lazy: `nf_register_net_hooks()` happens only when the first mapping is added.
- Integration role: netlink commands add/delete/query/flush mappings; `ila_nf_input()` invokes translation during `NF_INET_PRE_ROUTING`; per-net init/exit allocate hash locks, init/destroy the rhashtable, and unregister hooks before teardown.
- Risks: `parse_nl_config()` does not enforce required attributes here; `ila_xlat_nl_cmd_del_mapping()` drops the delete error and always returns `0`; matching only distinguishes `ifindex`, so other policy dimensions are absent in this file; `ila_xlat_addr()` assumes `skb->dev` and a valid pulled IPv6 header.
- Study notes: the key design is “rhashtable head + RCU side list” to support exact-key lookup with additional wildcard precedence; dump logic tracks `skip` inside a hash bucket chain to resume correctly after partial netlink dumps.
