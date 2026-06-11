# Research: sources/bpf-next/arch/alpha/include/uapi/asm/pal.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/pal.h`
Purpose: UAPI PALcode operation numbers. Key symbols: `PAL_halt`, `PAL_callsys`, `PAL_swpctx`, `PAL_tbi`, `PAL_whami`, etc. Role: numeric ABI consumed by low-level asm wrappers and possibly PAL-aware tools. Risks/study: split between common, VMS-specific, and OSF-specific PAL calls is explicit.
