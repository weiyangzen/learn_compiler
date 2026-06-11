# Research: sources/bpf-next/include/asm-generic/archrandom.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/archrandom.h`
- Purpose: generic fallback for architecture random/seed long retrieval.
- Important symbols: `arch_get_random_longs()` and `arch_get_random_seed_longs()`, both returning 0.
- Dependencies/integration: architecture code overrides these when hardware RNG support exists; generic code can probe the return count.
- Risks/study notes: zero means “no architectural randomness available,” not failure via errno. Callers must handle partial/absent fills.
