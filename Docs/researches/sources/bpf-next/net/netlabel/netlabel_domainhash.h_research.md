# Research: sources/bpf-next/net/netlabel/netlabel_domainhash.h

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_domainhash.h`
- Purpose: type and API declarations for the NetLabel domain hash.
- Important symbols: `NETLBL_DOMHSH_BITSIZE`, `struct netlbl_dommap_def`, `struct netlbl_domaddr4_map`, `struct netlbl_domaddr6_map`, `struct netlbl_dom_map`, lookup/removal/walk prototypes, and container helpers `netlbl_domhsh_addr4_entry()` / `_addr6_entry()`.
- Dependencies: `netlabel_addrlist.h` plus forward-visible CIPSO/CALIPSO DOI pointer usage via unions.
- Integration role: shared internal schema for domain mappings used across config, runtime KAPI, management Netlink, and teardown code.
- Risks: `def` is a tagged union keyed by `type`; misuse without checking `type` would be unsafe. The header exposes both direct mappings and address-selector subentries, so callers must understand which layer they are operating on.
- Study notes: `struct netlbl_dom_map` stores `domain`, `family`, `valid`, list linkage, and an RCU head, reflecting the table’s concurrent read-mostly design.
