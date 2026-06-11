# Research: sources/binutils-gdb/gold/testsuite/arm_branch_out_of_range.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_branch_out_of_range.sh`
Verifies that out-of-range branch cases are rewritten through stubs, checking both the call sites and the veneer bodies/literals in multiple ARM and Thumb modes. The integration role is to pin down gold’s branch-relaxation output; study it as a catalogue of expected veneer shapes.
