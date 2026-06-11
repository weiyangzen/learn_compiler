# Research: sources/bpf-next/arch/riscv/include/asm/sparsemem.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/sparsemem.h`
Sparsemem tuning constants. When `CONFIG_SPARSEMEM` is enabled it fixes `MAX_PHYSMEM_BITS` to 56 on RV64 or 32 on RV32 and `SECTION_SIZE_BITS=27`. Integration role is memory model sizing; notable detail is this differs from `MAX_POSSIBLE_PHYSMEM_BITS` in pgtable headers.
