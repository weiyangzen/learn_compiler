# Research: sources/bpf-next/include/linux/netfilter/ipset/ip_set_hash.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/ipset/ip_set_hash.h`
Shared defaults for hash-based ipset implementations.

- Important symbols: `IPSET_DEFAULT_HASHSIZE`, `IPSET_MIMINAL_HASHSIZE` (note the spelling in the symbol), `IPSET_DEFAULT_MAXELEM`, `IPSET_DEFAULT_PROBES`, `IPSET_DEFAULT_RESIZE`.
- Dependencies: only includes the matching uapi hash header.
- Integration role: provides policy defaults for hash set creation/resizing behavior.
- Risks: the misspelled `IPSET_MIMINAL_HASHSIZE` is part of the internal API now; code must use the exact symbol name.
- Study notes: combine with concrete hash set sources to see how defaults map to resize/load-factor policy.
