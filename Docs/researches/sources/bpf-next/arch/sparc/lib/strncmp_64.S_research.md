# Research: sources/bpf-next/arch/sparc/lib/strncmp_64.S

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/lib/strncmp_64.S`
Simpler Sparc64 `strncmp`, looping byte-by-byte until either string ends or the count reaches zero. It uses `lduba ... (ASI_PNF)` for the first source byte fetch and ordinary `ldub` for the second string.

This is a small exported primitive with architecture-specific load behavior from `<asm/asi.h>`. Study focus should be the exact zero/length termination order and why only the first load uses the non-faulting ASI variant.
