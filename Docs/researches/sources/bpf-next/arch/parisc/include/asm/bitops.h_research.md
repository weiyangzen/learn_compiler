# Research: sources/bpf-next/arch/parisc/include/asm/bitops.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/bitops.h`
Provides locked bit set/clear/test operations using the same hashed-lock scheme as atomics, and PA-specific inline asm for fast `__ffs` and `fls`. It integrates with generic bitmap and scheduler code; risks are mutation-side lock overhead and the fragility of the branchless PA asm sequences.
