# Research: sources/bpf-next/net/netfilter/xt_CT.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_CT.c`
- Purpose: `CT` and `NOTRACK` targets for attaching conntrack templates, helper/timeout/ecache settings, zones, or marking packets untracked.
- Key symbols: `xt_ct_target()`, `xt_ct_tg_check[_v0/_v1/_v2]()`, helper/timeout setters, `xt_ct_tg_destroy()`, multi-revision target table.
- Dependencies: conntrack core/templates/zones/helpers/timeouts/ecache, raw table usage, family-specific L4 proto extraction from iptables entry.
- Integration role: prepares skb conntrack state before normal tracking/NAT logic sees the packet; `NOTRACK` is the minimal untracked path.
- Risks/study notes: revision handling preserves UAPI layouts while storing a kernel-only `ct` pointer; helper and timeout names must be NUL-terminated; namespace refs and helper refs need exact destroy-time cleanup.
