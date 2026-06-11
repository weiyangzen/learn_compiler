# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-1.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-1.s`
Positive coverage for SME2 ZA/Z movement syntax: `mov` and `mova` both directions, full ZA rows/quarters, horizontal/vertical slices (`za0h`, `za0v`, etc.), two-register and four-register tuples, and raw `.inst` encodings for valid/invalid MOVA opcodes. Important details are tuple alignment patterns and selector syntax like `za0h.b[w12, 0:1]`. It integrates as the main acceptance suite for ZA movement grammar and exact encodings; the embedded `.inst` lines are useful study anchors for hand-checking opcode decoding.
