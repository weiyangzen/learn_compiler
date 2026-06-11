# Research: sources/binutils-gdb/gold/testsuite/arm_fix_v4bx.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_fix_v4bx.sh`
Checks three modes: plain `--fix-v4bx`, `--fix-v4bx-interworking`, and no fix. It verifies rewritten sequences like `mov pc, r0` or a `tst/moveq/bx` sequence; risk is that the test is tightly coupled to exact canonical rewrites.
