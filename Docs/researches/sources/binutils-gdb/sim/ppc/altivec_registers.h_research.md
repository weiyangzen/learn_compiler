# Research: sources/binutils-gdb/sim/ppc/altivec_registers.h

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/ppc/altivec_registers.h`
Defines the in-memory Altivec register representation: `vreg` as a 128-bit union exposed as bytes/halfs/words, `vscreg`, and `struct altivec_regs` holding 32 vector registers plus `vscr`. It also provides register access macros `VR(N)` and `VSCR`, plus endian-fixup helpers `AV_BINDEX` and `AV_HINDEX` that remap element indices on little-endian hosts. Integration-wise, this is the ABI for all Altivec semantics and state save/restore inside PSIM. Study note: host endianness matters only for instructions whose semantics depend on element ordering, and the visible static lookup tables are part of that compensation.
