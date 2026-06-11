# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-topaddr.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-topaddr.s`
Purpose: smallest top-address disassembly edge case. `addr_top` is `-1`/max address, and `lb t0, -1(zero)` checks whether absolute rendering recognizes top-of-space instead of misformatting the signed offset. Integration role is simple regression guard for address canonicalization.
