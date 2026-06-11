# Research: sources/bpf-next/net/netfilter/xt_conntrack.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_conntrack.c`
- Purpose: `conntrack` match, a broad conntrack-aware predicate covering state, status, direction, L3/L4 addresses and ports, and expiry windows.
- Key symbols: `conntrack_mt()` is the common evaluator; `ct_proto_port_check()` and `_v3()` handle exact vs ranged ports; helper wrappers `conntrack_mt_v1/v2/v3` bind ABI revisions to `xt_conntrack_mtinfo{1,2,3}`.
- Dependencies/integration: uses `nf_ct_get()`, tuple data from `ct->tuplehash`, `nf_ct_protonum()`, conntrack status bits, and xtables revisioned registration in `conntrack_mt_reg[]`.
- Risks/study notes: boolean expressions heavily use XOR-with-invert idioms and are easy to misread; behavior for untracked/invalid packets is special-cased before deeper field checks; revision 3 adds port ranges, so ABI study should compare userspace struct layouts, not just logic.
