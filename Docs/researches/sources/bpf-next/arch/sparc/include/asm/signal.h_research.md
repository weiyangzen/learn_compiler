# Research: sources/bpf-next/arch/sparc/include/asm/signal.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/signal.h`
Purpose: small signal ABI shim over UAPI, advertising `__ARCH_HAS_KA_RESTORER` and `__ARCH_HAS_SA_RESTORER`. Integration is with generic signal code that needs explicit user restorer support. No major local logic.
