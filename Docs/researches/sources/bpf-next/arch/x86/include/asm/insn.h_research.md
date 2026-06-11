# Research: sources/bpf-next/arch/x86/include/asm/insn.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/insn.h`
Defines the in-memory representation of a decoded x86 instruction, endian-aware field accessors, many prefix/modrm/vex helpers, and the main decode API. It is the core decoder data structure used by kprobes/emulation/etc.; study the lazy “got” fields, field-offset helpers, and special predicates like `insn_masking_exception()`.
