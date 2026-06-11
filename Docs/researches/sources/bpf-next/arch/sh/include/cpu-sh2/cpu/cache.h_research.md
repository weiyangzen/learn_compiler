# Research: sources/bpf-next/arch/sh/include/cpu-sh2/cpu/cache.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh2/cpu/cache.h`
- Purpose/key symbols: SH-2 cache geometry and CCR definitions, including SH7619-specific register addresses, cache enable/invalidate bits, and physical address mask.
- Dependencies/integration/risks: Hardware control constants consumed by cache management code. Risk is subtype specificity: only SH7619 defines the full register map here.
