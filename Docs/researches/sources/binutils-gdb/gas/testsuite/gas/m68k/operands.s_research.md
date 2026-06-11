# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/operands.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/operands.s`
Large operand-syntax conformance suite for m68k, explicitly covering both MIT and Motorola spellings, including register direct, all indirect/indexed modes, memory-indirect pre/postindexed, PC-relative variants, zero-base/index registers (`%za1`, `%zd1`, `%zpc`), absolute/immediate forms, and `cmpi`/`cmp` immediate spellings. It depends heavily on operand parser correctness and is paired by comment with expected-output maintenance elsewhere (`op68000.d`). Main risk is parser ambiguity around indexed and memory-indirect syntax; study it as the canonical visible catalog of accepted operand spellings.
