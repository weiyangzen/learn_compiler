# Research: sources/bpf-next/arch/riscv/include/asm/elf.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/elf.h`
Collects ELF ABI policy for RISC-V: machine/class checks, hwcap export, ET_DYN base, AUXV cache descriptors, compat personality changes, and VDSO additional pages support. Integration touches exec, cacheinfo, cpufeature, compat, and core dumping; risks are user ABI visible because these macros shape loader behavior, auxiliary vectors, and core register layout.
