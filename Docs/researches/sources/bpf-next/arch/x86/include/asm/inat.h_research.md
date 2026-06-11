# Research: sources/bpf-next/arch/x86/include/asm/inat.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/inat.h`
Defines the x86 instruction-attribute encoding scheme, prefix/group/immediate constants, lookup APIs, and inline query helpers used by the instruction decoder. It is foundational for decoding and instrumentation subsystems; study the packed bitfield protocol rather than raw masks, because comments explicitly warn that internal bit assignments are unstable.
