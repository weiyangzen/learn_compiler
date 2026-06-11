# Research: sources/bpf-next/arch/powerpc/boot/pseries-head.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/pseries-head.S`
Purpose: pSeries entry stub. Key symbols: `_zimage_start` does `FIXUP_ENDIAN` then branches to `_zimage_start_lib`. Dependencies: `ppc_asm.h`. Role: endian normalization for pSeries before common boot code. Risks/study: extremely thin by design.
