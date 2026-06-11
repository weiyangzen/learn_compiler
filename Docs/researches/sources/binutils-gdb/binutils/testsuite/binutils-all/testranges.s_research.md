# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/testranges.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/testranges.s`
Purpose: generic assembler version of the range-ordering regression. Key symbols/config: same `start/sub/end`, `.debug_ranges` with `range_sub` before `range_cu`, and `.debug_info` DIEs referring to those offsets. Integration: validates non-monotonic `.debug_ranges` references on non-IA64 targets. Risks/study: alignment padding at `debugE` avoids accidental extra-CU parsing on some targets.
