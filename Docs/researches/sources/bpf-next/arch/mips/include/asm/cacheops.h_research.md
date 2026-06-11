# Research: sources/bpf-next/arch/mips/include/asm/cacheops.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/cacheops.h`
Purpose: symbolic encodings for MIPS `cache` instruction operations across CPU families. Key symbols: `Cache_I/D/S/T`, `Index_*`, `Hit_*`, `Cache_Barrier`, Loongson- and R10k-specific op names. Integration: used by low-level cache-maintenance code and BMIPS helpers. Study note: this file is pure opcode taxonomy, not executable logic.
