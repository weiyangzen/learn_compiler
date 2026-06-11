# Research: sources/bpf-next/arch/s390/include/asm/asm.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/asm.h`
Purpose/role: abstracts condition-code extraction for inline asm depending on compiler support for flag output operands. Key macros are `CC_IPM`, `CC_OUT`, `CC_TRANSFORM`, `CC_CLOBBER`, and `CC_CLOBBER_LIST`.

Dependencies/integration: used by CPACF, CPU-MF, and other instruction wrappers that need a portable condition-code result. Study note: the fallback path materializes CC with `ipm` and then shifts away the program-mask bits.
