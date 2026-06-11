# Research: sources/binutils-gdb/gold/testsuite/arm_branch_in_range.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_branch_in_range.sh`
Greps disassembly outputs for exact encodings and target addresses of in-range ARM/Thumb branch instructions, covering `bl`, `blx`, `b.n`, and `beq.n`. It integrates several source files not all shown here; the test is intentionally exact and therefore sensitive to formatting or disassembler style changes.
