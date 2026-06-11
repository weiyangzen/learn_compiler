# Research: sources/bpf-next/arch/s390/include/asm/vmlinux.lds.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/vmlinux.lds.h`
Linker-script macros for `.boot.data` and `.boot.preserved.data`, mirroring the section annotations in `asm/sections.h`. Deterministic sorting by alignment then name is the visible strategy for decompressor/kernel layout identity.
