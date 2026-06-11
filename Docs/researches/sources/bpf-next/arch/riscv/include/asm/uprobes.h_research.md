# Research: sources/bpf-next/arch/riscv/include/asm/uprobes.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/uprobes.h`
RISC-V uprobe ABI definitions. It fixes max instruction bytes, breakpoint encoding/size depending on compressed ISA, defines `arch_uprobe_task` and `arch_uprobe`, and declares breakpoint/single-step handlers under `CONFIG_UPROBES`. Integration role is user-space instruction patch/trap support; risk is compressed-vs-uncompressed instruction sizing.
