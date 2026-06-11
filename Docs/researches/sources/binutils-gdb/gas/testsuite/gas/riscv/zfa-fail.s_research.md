# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zfa-fail.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfa-fail.s`
Purpose: negative coverage for `Zfa` literal and conversion diagnostics. Symbols/config: `target`; bad `fli` literal keywords, missing rounding mode for `fcvtmod.w.d`, reserved rounding modes, and an invalid mode token. Dependencies/integration: exercises literal parser and semantic rounding-mode validation. Risks/study: valuable because comments state the intended error category per block.
