# Research: sources/bpf-next/net/netfilter/nft_objref.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_objref.c`
Purpose: reference nft objects directly by name/type or indirectly through object-valued sets, then invoke the referenced object’s eval method. Important symbols are `nft_objref_eval()`, `nft_objref_map_eval()`, `nft_objref_validate_obj_type()`, and select ops choosing immediate vs set-backed lookup. Dependencies/integration: integrates object lookup/use counts, set binding lifecycle for object maps, and special hook validation for certain object types like `NFT_OBJECT_SYNPROXY`. Risks/study notes: immediate refs manage object `use` refs directly, while map refs inherit set lifetime rules; validation is intentionally type-aware, not purely generic.
