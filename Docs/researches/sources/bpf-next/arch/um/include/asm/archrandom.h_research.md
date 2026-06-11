# Research: sources/bpf-next/arch/um/include/asm/archrandom.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/archrandom.h`
- Purpose: UML arch-random implementation.
- Important symbols: `os_getrandom()` declaration, `arch_get_random_longs()`, `arch_get_random_seed_longs()`.
- Dependencies/integration: uses host RNG through `os_getrandom()`.
- Risks/study notes: seed-longs path is hardwired to return `0`, so only ordinary random longs are supported here.
