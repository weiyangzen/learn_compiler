# Research: sources/bpf-next/arch/arm64/include/asm/brk-imm.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/brk-imm.h`
Purpose: central registry of `BRK #imm16` values used by probes, kgdb, BUG/WARN, KASAN, UBSAN, and CFI traps. Key symbols: `KPROBES_BRK_IMM`, `BUG_BRK_IMM`, `KASAN_BRK_IMM`, `UBSAN_BRK_IMM`, `CFI_BRK_IMM_*`. Depends on `GENMASK`; integrates with exception decoding and trap generation. Risks/study: these imm ranges are ABI-like within the kernel trap ecosystem, so collisions matter.
