# Research: sources/bpf-next/arch/mips/include/asm/arch_hweight.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/arch_hweight.h`
Purpose: architecture-specific hweight/popcount helpers. Key symbols: `__arch_hweight32/16/8/64`. Dependencies/integration: uses compiler builtins when `ARCH_HAS_USABLE_BUILTIN_POPCOUNT`, otherwise falls back to generic bitops. Study note: 16/8-bit variants explicitly mask before counting.
