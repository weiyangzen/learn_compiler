# Research: sources/binutils-gdb/gas/testsuite/gas/i386/lea.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/lea.s`
Purpose: extensive `lea` semantics/parser test in 32-bit mode, including segment overrides, `eiz`, 16-bit address forms, operand-size mismatches, and immediate-like operands. Important symbols/config: `start`, `.allow_index_reg`, `sym`, `{nooptimize}`, `addr16`; integration role: validates `lea` acceptance rules independent of normal memory-load semantics; risks/study notes: many lines are about what GAS treats as an address expression even when it looks like a plain constant.
