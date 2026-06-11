# Research: sources/bpf-next/arch/x86/include/asm/imr.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/imr.h`
Defines Intel Quark isolated-memory-region masks, constants, and add/remove APIs. It is a small platform-specific protection interface; the main caveat is that access masks intentionally mirror firmware/hardware definitions, including reserved-bit-inclusive “access all” values.
