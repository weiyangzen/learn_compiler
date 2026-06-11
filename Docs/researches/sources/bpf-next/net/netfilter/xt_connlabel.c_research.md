# Research: sources/bpf-next/net/netfilter/xt_connlabel.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_connlabel.c`
- Purpose: `connlabel` match that tests and optionally sets connection tracking labels.
- Key symbols: `connlabel_mt()`, options `XT_CONNLABEL_OP_INVERT/SET`, label subsystem ref management in check/destroy.
- Dependencies: conntrack labels extension and ecache notification `IPCT_LABEL`.
- Integration role: stateful tagging/matching primitive for per-connection policy.
- Risks/study notes: absent conntrack or labels extension causes the match to behave as invert-only fallback; `SET` both matches and mutates state.
