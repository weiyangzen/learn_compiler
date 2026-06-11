# Research: sources/bpf-next/arch/arm64/include/asm/bitrev.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/bitrev.h`
Purpose: bit-reversal helpers using the AArch64 `rbit` instruction. Key symbols: `__arch_bitrev32`, plus 16/8-bit wrappers derived from the 32-bit form. Depends only on integer types and inline asm; integrates into generic bit-reversal helpers as the arch-optimized implementation. Risks/study: 16/8-bit helpers rely on widening then shifting, so end result is correct only because `rbit` acts on the widened value first.
