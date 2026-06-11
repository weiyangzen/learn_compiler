# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/parallel-2.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/parallel-2.s`
Purpose: regression test around parallelization near debug symbols. Important symbols/config: `add`, `st`, `addi`, `.debugsym .LM568`, `bc.s test`. Dependencies/integration: likely ensures automatic packing or motion is not confused by debug pseudo-ops. Risks/study notes: subtle because the interesting behavior is layout/parallel inference, not the instructions themselves.
