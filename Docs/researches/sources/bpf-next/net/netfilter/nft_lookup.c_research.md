# Research: sources/bpf-next/net/netfilter/nft_lookup.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_lookup.c`
Purpose: perform set membership or map lookup from a source register, optionally copying mapped data to a destination register and running element expressions. Important symbols are retry-aware `nft_set_do_lookup()`, `nft_lookup_eval()`, and binding/validation logic for verdict maps. Dependencies/integration: depends on nft set backends, generation sequencing (`base_seq`) to avoid false misses across commits, catchall elements, and set binding lifecycle. Risks/study notes: retpoline-specific backend dispatch in `__nft_set_do_lookup()` is a hot-path optimization; verdict maps require extra validation walking elements and catchalls.
