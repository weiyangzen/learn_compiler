# Research: sources/bpf-next/arch/csky/kernel/module.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/module.c`
Handles ELF RELA relocations for C-SKY loadable modules. It supports `R_CSKY_32`, `PC32`, `ADDR_HI16`, `ADDR_LO16`, and a CK810-specific `jsri` rewrite into `lrw` + `jsr` when needed; unknown relocation types fail module load. This is ABI/binary-tooling critical, and the main study point is that some call relocations require instruction-form rewriting rather than a simple addend write.
