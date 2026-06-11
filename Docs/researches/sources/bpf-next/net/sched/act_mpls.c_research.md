# Research: sources/bpf-next/net/sched/act_mpls.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_mpls.c`
- Purpose: MPLS TC action implementing POP, PUSH, MAC_PUSH, MODIFY, and DEC_TTL; the data path is `tcf_mpls_act()`, and label-stack entry synthesis is isolated in `tcf_mpls_get_lse()`.
- Important symbols/deps: netlink validation in `tcf_mpls_init()` enforces action-specific attribute matrices; default TTL is taken from `net->mpls.default_ttl` when available or falls back to `255`. The action uses `skb_mpls_pop()`, `skb_mpls_push()`, `skb_mpls_update_lse()`, and `skb_mpls_dec_ttl()`, with params swapped by RCU through `m->mpls_p`.
- Risks/study notes: ingress temporarily pushes back the MAC header before MPLS helpers run, then restores state afterward. `MAC_PUSH` and `DEC_TTL` are explicitly not offloadable. Study the difference between `PUSH` vs `MAC_PUSH` and the `set_bos` logic in `tcf_mpls_get_lse()`.
