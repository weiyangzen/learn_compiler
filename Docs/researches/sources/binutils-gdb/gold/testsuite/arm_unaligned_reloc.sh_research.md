# Research: sources/binutils-gdb/gold/testsuite/arm_unaligned_reloc.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_unaligned_reloc.sh`
Checks both the linked image values and the relocation records for the unaligned data test. It integrates two outputs (`.stdout` and `_r.stdout`); failure would indicate either incorrect relocation math or incorrect preservation of unaligned relocation entries.
