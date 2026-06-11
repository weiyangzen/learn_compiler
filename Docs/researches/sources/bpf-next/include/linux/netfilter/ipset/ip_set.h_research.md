# Research: sources/bpf-next/include/linux/netfilter/ipset/ip_set.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/ipset/ip_set.h`
Main internal ipset API header defining set/type abstractions, extensions, kernel/userspace ADT operations, and helpers for timeout/counter/comment/skbinfo handling.

- Important symbols: `struct ip_set`, `struct ip_set_type`, `struct ip_set_type_variant`, `struct ip_set_ext`, `struct ip_set_adt_opt`, `ipset_adtfn`, extension enums/macros like `SET_WITH_TIMEOUT()` and `ext_*()`, and API functions `ip_set_add()/del()/test()`.
- Configuration/ABI details: revisioning is explicit through `revision_min/max`, `create_flags[]`, `IPSET_REVISION_MAX`; element capabilities are described by feature bits (`IPSET_TYPE_*`) and extension bits (`IPSET_EXT_*`).
- Dependencies: netfilter core, xtables, netlink, IPv4/IPv6 headers, vmalloc, and uapi ipset definitions. Runtime operations depend on skb parsing and netlink attribute policies.
- Integration role: this is the contract between ipset core and concrete set implementations. Types register `struct ip_set_type`, provide a `variant`, and use shared helpers for extensions, timeout normalization, dumping, and set lookup/reference management.
- Risks: extension layout is manual via `offset[]`, so mismatched `ext_size`/alignment or wrong extension enablement can corrupt element storage. Timeout semantics are jiffies-based and distinguish permanent/disabled/default values with special constants.
- Study notes: understand three layers: type metadata (`ip_set_type`), runtime instance (`ip_set`), and variant methods (`kadt/uadt/adt[]`). The extension macros are key to reading concrete bitmap/hash/list set implementations.
