# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-coproc.s

Source group: `group-000254-aea664fd4643`
Grouped report: `Docs/researches/groups/group-000254-aea664fd4643_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-coproc.s`
- Purpose: ColdFire coprocessor syntax/encoding coverage for two coprocessor units, `cp0` and `cp1`.
- Important symbols: `start` is the entry; `zero` and `one` are branch targets used by `cp0bcbusy` and `cp1bcbusy`.
- Key instructions/configuration: mirrors `cp0*` and `cp1*` forms for loads/stores in generic, byte, word, and long variants (`cp?ld`, `cp?ldb`, `cp?ldw`, `cp?ldl`, `cp?st*`); uses diverse addressing modes including register direct, `(%a0)`, `(%a0)+`, `-(%a0)`, and `16(%a0)`; also includes `cp?nop #8`.
- Dependencies: relies on the ColdFire coprocessor backend understanding coprocessor numbers, register/immediate field positions, and special mnemonics like `bcbusy`.
- Integration role: broad positive coverage for operand-order parsing and encoding symmetry between cp0 and cp1.
- Risks/study notes: the repeated cp0/cp1 blocks are meant to catch backend aliasing or numbering bugs; immediate fields like `#1,#0x123` vs `#3,#0` are likely testing width/placement constraints.
