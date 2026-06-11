# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-bad.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-bad.s`
Handcrafted illegal AMX encodings with `.insn`, covering wrong VEX `W/L/R/B/VVVV`, bad `tileloadd` R/M usage, and duplicate-TMM restrictions; role is byte-level validator of decoder constraints; risk is low-level prefix semantics changing underneath.
