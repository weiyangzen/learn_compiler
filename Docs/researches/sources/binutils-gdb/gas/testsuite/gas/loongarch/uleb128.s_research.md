# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/uleb128.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/uleb128.s`
Purpose: tests `.uleb128` emission for symbol differences across alignment and spacing boundaries. Important symbols/config: `L1`..`L4`, `.space`, `.p2align`, `.uleb128 L2 - L1` and `L4 - L3`. Dependencies/integration: checks assembler computation of relocatable deltas before ULEB encoding. Risks/study notes: alignment-fill bytes are part of the encoded delta, so layout matters.
