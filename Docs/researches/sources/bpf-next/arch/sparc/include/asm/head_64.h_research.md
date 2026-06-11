# Research: sources/bpf-next/arch/sparc/include/asm/head_64.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/head_64.h`
Purpose: SPARC64 early boot/trap constants and CPU-identification branch macros. Important symbols: `SET_GL`, `GET_GL_GLOBAL`, `KERNBASE`, `PTREGS_OFF`, `RTRAP_PSTATE*`, CPU ID constants, `BRANCH_IF_*` macros. Dependencies: `pstate.h`, privileged `rdpr` access, globals like `is_sun4v`. Integration role: used by early/trap assembly to set privileged state and select CPU-family-specific paths. Risks/study notes: branch macros inspect `%ver` and embed exact manufacturer/implementation values; mistakes here mis-route low-level errata handling.
