# Research: sources/bpf-next/include/linux/netfilter/ipset/ip_set_bitmap.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/ipset/ip_set_bitmap.h`
Tiny shared constants header for bitmap-based ipset implementations.

- Important symbols: `IPSET_BITMAP_MAX_RANGE` and enum values `IPSET_ADD_STORE_PLAIN_TIMEOUT`, `IPSET_ADD_FAILED`, `IPSET_ADD_START_STORED_TIMEOUT`.
- Dependencies: only includes the corresponding uapi bitmap definitions.
- Integration role: provides shared limits and add-path status codes used by bitmap family implementations.
- Risks: the enum uses mixed negative/positive status values, so callers need to treat them as semantic result codes rather than plain booleans.
- Study notes: useful only in combination with bitmap set implementation sources.
