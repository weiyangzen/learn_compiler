# Research: sources/bpf-next/arch/riscv/include/asm/word-at-a-time.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/word-at-a-time.h`
Word-at-a-time string-scan primitives. It defines zero-byte detection masks, `find_zero`, and optional `load_unaligned_zeropad()` that uses an extable-backed unaligned load from kernel memory. Integration role is optimized string/memory scanning; study point is fault-tolerant page-crossing unaligned loads.
