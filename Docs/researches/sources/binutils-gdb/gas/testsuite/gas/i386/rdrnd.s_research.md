# Research: sources/binutils-gdb/gas/testsuite/gas/i386/rdrnd.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/rdrnd.s`
Covers `rdrand` on 16-bit and 32-bit GPRs in both syntaxes; `foo` anchors the test; depends on ISA-feature opcode recognition and register-width parsing; role is basic acceptance/disassembly coverage for hardware RNG instructions; risk is syntax-specific width aliasing.
