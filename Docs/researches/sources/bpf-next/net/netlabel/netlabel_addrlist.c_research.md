# Research: sources/bpf-next/net/netlabel/netlabel_addrlist.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netlabel/netlabel_addrlist.c`
- Purpose: implementation of ordered IPv4/IPv6 address lists used by NetLabel mappings, plus audit-format helpers.
- Key symbols: search APIs `netlbl_af4list_search[_exact]()` and `netlbl_af6list_search[_exact]()`; insertion APIs `netlbl_af4list_add()` / `netlbl_af6list_add()` maintain widest-mask-first ordering; removal APIs mark entries invalid and delete with RCU; audit helpers format addresses and prefix lengths.
- Dependencies/integration: list traversal uses RCU; IPv6 pieces are conditional on `CONFIG_IPV6`; audit helpers are conditional on `CONFIG_AUDIT`.
- Risks/study notes: list ordering is part of lookup correctness/performance because searches return the first matching prefix. Removal sets `valid = 0` before `list_del_rcu()`, matching the header’s iteration helpers that skip invalid nodes.
