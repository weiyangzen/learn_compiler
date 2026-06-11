# Research: sources/bpf-next/arch/sparc/include/uapi/asm/apc.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/apc.h`
Purpose: UAPI for the APC power-management driver on older SPARC systems. Important symbols: APC ioctl numbers, register offsets, bit masks, and value enums for fan, convenience power, and bit ports; dependency is `linux/ioctl.h`. Integration/risk/study: user space and kernel driver must agree on these exact ioctl encodings and one-byte register semantics.
