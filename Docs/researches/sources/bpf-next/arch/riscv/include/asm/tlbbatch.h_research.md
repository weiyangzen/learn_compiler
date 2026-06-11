# Research: sources/bpf-next/arch/riscv/include/asm/tlbbatch.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/tlbbatch.h`
Arch payload for deferred TLB unmap batching. It currently contains only a `cpumask` inside `arch_tlbflush_unmap_batch`. Integration role is small but important state carrier for `arch_tlbbatch_*` APIs.
