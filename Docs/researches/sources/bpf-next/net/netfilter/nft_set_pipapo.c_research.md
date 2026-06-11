# Research: sources/bpf-next/net/netfilter/nft_set_pipapo.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_set_pipapo.c`
- Purpose: implements the PIPAPO interval/set backend for concatenated ranged fields, using per-field lookup tables plus rule-mapping tables to classify arbitrary concatenations of ranges.
- Important symbols: `pipapo_refill()`, `pipapo_get_slow()/pipapo_get()`, `pipapo_insert()/expand()/map()/drop()`, clone/commit/abort paths, `nft_pipapo_lookup()`, `nft_pipapo_insert()`, `nft_set_pipapo_type`, optional `nft_set_pipapo_avx2_type`.
- Dependencies/integration: depends on structures from `nft_set_pipapo.h`, per-CPU scratch maps, local BH disabling, RCU-swapped `match` vs transaction `clone`, nft GC transactions, and optionally AVX2 lookup helpers.
- Risks: algorithmic complexity and memory growth are high; correctness depends on the unusual `match`/`clone` split and the datapath using genmask `0` until commit swaps pointers; many resize/overflow guards exist because rule expansion can explode for ranges.
- Study notes: three non-obvious behaviors matter most when reading this file: lookup is bitmap intersection across fields, insertion expands ranges into composing netmasks, and commit is copy-on-write rather than in-place mutation. Opportunistic GC happens during commit, not from a periodic worker.
