# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_alias_32.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_alias_32.s`
Purpose: alias-mnemonic coverage for LA32. Important symbols/config: `move`, `li.w`, `nop`, `ret`, `jr`, signed-branch aliases, and LA32R counter aliases. Dependencies/integration: tests alias expansion into canonical encodings. Risks/study notes: alias support is assembler-owned and easy to regress independently of core opcode tables.
