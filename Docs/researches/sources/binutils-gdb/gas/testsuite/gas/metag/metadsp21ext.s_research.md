# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21ext.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21ext.s`
Tiny MetaG DSP extension acceptance test. It places two `D`-class instructions in `.text`, varying the first source between `D0.0` and `AC0.0`; dependency/integration is purely the MetaG GAS opcode parser/encoder, with risk that coverage is extremely narrow and only checks these operand forms.
