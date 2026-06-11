# Research: sources/bpf-next/arch/riscv/include/asm/pgtable-32.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/pgtable-32.h`
RV32 page-table geometry and PTE-bit definitions layered on `pgtable-nopmd`. It fixes `PGDIR_SHIFT=22`, `MAX_POSSIBLE_PHYSMEM_BITS=34`, `_PAGE_PFN_MASK=GENMASK(31,10)`, and makes L4/L5 enable flags compile-time-false stubs. Integration role is providing the 32-bit branch of `asm/pgtable.h`; risk is low but important detail is that cache/IO memory type bits are all zero on RV32 here.
