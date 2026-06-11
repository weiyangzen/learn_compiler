# Research: sources/bpf-next/arch/riscv/include/asm/pgtable.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/pgtable.h`
Top-level RISC-V virtual-memory layout and PTE/PMD/PUD/PGD manipulation API. It defines kernel/user VA layout (`KERNEL_LINK_ADDR`, `VMALLOC_*`, `BPF_JIT_REGION_*`, `TASK_SIZE`, `VA_BITS`), protection templates (`PAGE_*`, `PAGE_KERNEL_*`), PTE/PMD helpers, TLB update hooks, swap encoding, THP helpers, and safe higher-level setters. Dependencies span page-table subheaders, CPU feature alternatives, page-table checking, TLB flush, compat mode, and sparsemem; this is the central contract between arch MMU code and generic Linux MM. Risk/study points: many semantics depend on optional ISA extensions (`SVNAPOT`, `SVADU`, `SVVPTC`, T-Head PMA handling), and some helpers intentionally treat temporary THP split states as “present”.
