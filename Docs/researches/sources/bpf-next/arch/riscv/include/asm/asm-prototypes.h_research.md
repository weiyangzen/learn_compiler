# Research: sources/bpf-next/arch/riscv/include/asm/asm-prototypes.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/asm-prototypes.h`
Collects assembly-visible C prototypes for trap handlers, fork return paths, vector helpers, and some compiler runtime helpers (`__ashlti3` etc.). It depends on `ftrace.h` and generic asm prototypes; study notes are the `CONFIG_RISCV_ISA_V`/`CONFIG_MMU` gating and the centrality of these declarations to entry/exit assembly linkage.
