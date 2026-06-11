# Research: sources/bpf-next/arch/riscv/include/asm/tlb.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/tlb.h`
Arch `mmu_gather` flush policy hook. `tlb_flush()` chooses full-mm vs range flush based on `fullmm`, `need_flush_all`, and `freed_tables`, then includes generic TLB teardown helpers. Integration role is batched unmap teardown; risk is correctness/performance balance in flush granularity.
