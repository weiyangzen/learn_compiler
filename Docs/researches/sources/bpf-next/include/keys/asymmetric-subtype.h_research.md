# Research: sources/bpf-next/include/keys/asymmetric-subtype.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/asymmetric-subtype.h`
Subtype interface for asymmetric keys. `struct asymmetric_key_subtype` binds describe/destroy/query/EDS/verify operations to a subtype name, and the inline `asymmetric_key_subtype()` accessor retrieves the subtype pointer from `key->payload.data[asym_subtype]`. Risk/study note: payload slot conventions are defined elsewhere and must stay consistent with `asymmetric-type.h`.
