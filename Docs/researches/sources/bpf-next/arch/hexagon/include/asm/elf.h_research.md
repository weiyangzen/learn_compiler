# Research: sources/bpf-next/arch/hexagon/include/asm/elf.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/elf.h`
Hexagon ELF ABI definition file. It lists relocation types, core-register copy macros, ELF class/data/arch values, eflags by arch version, ET_DYN base, platform/HWCAP stubs, and declares `arch_setup_additional_pages`. This is binary-interface critical; study note is that it still uses direct core-copy macros rather than regset-driven abstraction.
