# Research: sources/bpf-next/arch/mips/include/asm/asm-prototypes.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/asm-prototypes.h`
Purpose: assembler-visible/prototype aggregation for common low-level helpers. Key symbols: `clear_page_cpu()`, `copy_page_cpu()`, and included subsystem headers. Integration: central prototype header used by assembly/C boundary code. Study note: also pulls in `linux/uaccess.h` and MIPS-specific tracing/MMU headers.
