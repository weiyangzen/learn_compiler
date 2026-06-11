# Research: sources/bpf-next/arch/arm/include/uapi/asm/auxvec.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/auxvec.h`
Purpose: ARM UAPI auxvec definitions. Important symbols/config: `AT_SYSINFO_EHDR` set to `33` for VDSO location. Dependencies/integration: visible to libc/userspace ELF startup code. Risks/study: ABI header, so numeric stability matters.
