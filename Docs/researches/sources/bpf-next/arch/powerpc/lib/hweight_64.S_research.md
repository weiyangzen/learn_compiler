# Research: sources/bpf-next/arch/powerpc/lib/hweight_64.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/hweight_64.S`
Exports `__arch_hweight8/16/32/64` with runtime feature fixups selecting hardware popcount instructions or software fallbacks. Nested feature sections distinguish `POPCNTB` and `POPCNTD` capabilities and choose the shortest available reduction sequence. Integration role is arch-specific bitcount acceleration; trace the nested `BEGIN_FTR_SECTION` blocks if you need to understand what exact instruction sequence a given CPU will run.
