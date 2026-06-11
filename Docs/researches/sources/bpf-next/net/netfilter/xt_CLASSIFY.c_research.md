# Research: sources/bpf-next/net/netfilter/xt_CLASSIFY.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_CLASSIFY.c`
- Purpose: `CLASSIFY` target that writes `skb->priority` for qdisc classification.
- Key symbols: `classify_tg()`, per-family target registrations with hook masks for IPv4/IPv6/ARP.
- Dependencies: `xt_classify_target_info.priority`; no external subsystem state beyond skb priority consumption by traffic control.
- Integration role: pure packet metadata mutator, continuing traversal after setting priority.
- Risks/study notes: allowed hook set is narrow and family-specific; no validation beyond target size, so user-provided priority values pass through directly.
