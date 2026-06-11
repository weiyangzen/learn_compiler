# Research: sources/bpf-next/arch/riscv/include/asm/cpufeature.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/cpufeature.h`
Central ISA/cpu-feature description header: per-CPU vendor/arch/imp IDs, per-hart ISA bitmaps, extension metadata descriptors, unaligned-access probing state, static keys, and ELF hwcap export. Integration spans procfs/cpuinfo, user ISA exposure, misalignment policy, and feature validation; risks are mostly around keeping extension IDs, subset/superset relationships, and runtime fallback behavior coherent.
