# Research: sources/bpf-next/net/sched/em_ipset.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/em_ipset.c`
Purpose: ematch that delegates membership checks to netfilter ipset.

Important symbols/configuration: configuration payload is `struct xt_set_info`; `em_ipset_change()` resolves and pins the referenced ipset via `ip_set_nfnl_get_byindex()`, while `destroy()` releases it with `ip_set_nfnl_put()`.

Dependencies: ipset API, IPv4/IPv6 header presence checks, `xt_action_param`, `nf_hook_state`, and skb network-offset manipulation.

Integration role: `em_ipset_match()` derives L3 family from packet protocol, prepares `ip_set_adt_opt` and hook state, temporarily pulls skb to network-header-relative layout, then calls `ip_set_test()` with input/output device context.

Risks: only packets with IPv4 or IPv6 protocol are tested; correctness depends on temporary `skb_pull()/skb_push()` pairing; configuration is by ipset index, so userspace must manage ipset lifecycle consistently.

Study notes: the notable part is resource pinning during `change()` and the way matching reuses netfilter/ipset APIs rather than implementing its own parsing logic.
