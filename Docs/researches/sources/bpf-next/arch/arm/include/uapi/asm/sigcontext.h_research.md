# Research: sources/bpf-next/arch/arm/include/uapi/asm/sigcontext.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/sigcontext.h`
Purpose: user-visible signal context layout. Important symbols/config: `struct sigcontext` containing trap metadata, ARM GPRs, CPSR, and fault address. Dependencies/integration: signal frame construction/restoration and libc signal trampolines depend on this exact layout. Risks/study: “append only” comment highlights ABI immutability.
