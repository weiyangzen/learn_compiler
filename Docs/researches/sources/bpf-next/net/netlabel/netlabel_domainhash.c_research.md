# Research: sources/bpf-next/net/netlabel/netlabel_domainhash.c

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_domainhash.c`
- Purpose: central RCU-protected domain-to-labeling-policy map used to choose labeled vs unlabeled handling by domain and optionally by address family/address selector.
- Important symbols: `struct netlbl_domhsh_tbl`, globals `netlbl_domhsh`, `netlbl_domhsh_def_ipv4`, `netlbl_domhsh_def_ipv6`; lookup helpers `netlbl_domhsh_search()` / `_def()`; mutation APIs `netlbl_domhsh_add()`, `netlbl_domhsh_remove_entry()`, `netlbl_domhsh_remove[_af4/_af6]()`, `netlbl_domhsh_walk()`.
- Dependencies: address-list helpers from `netlabel_addrlist.h`, DOI ref APIs from CIPSO/CALIPSO, audit helpers, spinlock + RCU, and AF-specific list search/remove primitives.
- Integration role: all higher-level configuration and runtime labeling decisions in `netlabel_kapi.c`, `netlabel_mgmt.c`, and protocol teardown paths flow through this table.
- Risks: default `AF_UNSPEC` insertion for unlabeled clones a separate IPv6 default entry; address-selector merges move selector nodes from a temporary entry into an existing one; remove-by-address uses `synchronize_rcu()` and manual frees, which is safe but expensive.
- Study notes: validation is strict about legal `(family, type)` combinations, and reference release of attached DOI objects happens on removal, not on add.
