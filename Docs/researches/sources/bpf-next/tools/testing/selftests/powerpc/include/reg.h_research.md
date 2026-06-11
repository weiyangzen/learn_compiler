# Research: sources/bpf-next/tools/testing/selftests/powerpc/include/reg.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/include/reg.h`
Purpose: low-level register and SPR definitions used across the powerpc selftests. Important symbols include `mfspr/mtspr`, DEXCR/DSCR/AMR/TM constants, vector raw encodings, and asm snippets for bulk GPR/FPR loads. Integration is very broad; this header is effectively the architecture-specific register contract for the whole subtree.
