# Research: sources/bpf-next/arch/sparc/include/uapi/asm/psrcompat.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/psrcompat.h`
Purpose: SPARC64 compatibility helpers for synthesizing old 32-bit PSR views from V9 state. Important symbols: old `PSR_*` masks, fake `PSR_V8PLUS`, `PSR_XCC`, `tstate_to_psr()`, and `psr_to_tstate_icc()`. Integration/risk/study: compatibility depends on correct ICC/XCC bit remapping and the fake impl/version marker.
