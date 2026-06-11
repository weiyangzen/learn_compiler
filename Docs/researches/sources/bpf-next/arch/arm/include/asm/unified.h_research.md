# Research: sources/bpf-next/arch/arm/include/asm/unified.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/unified.h`
Purpose: unified-assembler-syntax helper macros spanning ARM vs Thumb-2 and A/R vs M-class. Key symbols/config: `.syntax unified`, `AR_CLASS`/`M_CLASS`, `ARM()`/`THUMB()`, `PSR_ISETSTATE`, `W()`/`WASM()`. Dependencies/integration: included by mixed C/asm headers needing ISA-conditional text generation. Risks/study notes: mostly macro glue, but many inline-asm headers depend on these wrappers for correct encoding.
