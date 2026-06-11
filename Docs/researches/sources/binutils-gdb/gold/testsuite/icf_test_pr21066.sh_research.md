# Research: sources/binutils-gdb/gold/testsuite/icf_test_pr21066.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_test_pr21066.sh`
Purpose: oracle ensuring template instantiations with distinct EH tables are not folded. It parses `icf_test_pr21066.map` and fails if both `first_exception` and `second_exception` specializations appear as kept and discarded folded peers. Study note: this is a negative fold check specialized to `capture_exception_of_type`.
