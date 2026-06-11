# Research: sources/bpf-next/net/netlabel/netlabel_addrlist.h

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netlabel/netlabel_addrlist.h`
- Purpose: public internal header for NetLabel IPv4/IPv6 address list node types, iteration helpers, and function prototypes.
- Key symbols: `struct netlbl_af4list` / `netlbl_af6list`; `netlbl_af{4,6}list_foreach*` macros; `__af{4,6}list_valid[_rcu]()` helpers that skip invalid entries; audit helper declarations or empty stubs.
- Dependencies/integration: depends on `list_head`, RCU, IPv6 types, and optionally audit.
- Risks/study notes: the iteration macros assume the “invalid but still linked” transitional state used by the `.c` file; consumers need to respect locking/RCU expectations documented on the function declarations.
