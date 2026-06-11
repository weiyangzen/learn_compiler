# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-addr32.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-addr32.s`
Purpose: checks MPX instructions under explicit address-size override bytes. Important items: raw `.byte 0x67` before `bndmk/bndmov/bndcl/bndcu/bndcn/bndstx/bndldx` with many addressing combinations. Integration role: encoding behavior when address size is forced to 32-bit in 64-bit mode. Risks/study notes: byte-driven test; no syntax switches, so meaning is in the prefixed encoding sequence.
