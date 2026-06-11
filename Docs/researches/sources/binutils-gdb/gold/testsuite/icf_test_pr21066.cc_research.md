# Research: sources/binutils-gdb/gold/testsuite/icf_test_pr21066.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_test_pr21066.cc`
Purpose: regression for ICF preserving exception metadata differences. It defines `first_exception`, `second_exception`, throwers, and template `capture_exception_of_type<E>` that catches type-specific exceptions; integration is to create same-code-looking instantiations with different `.gcc_except_table` semantics. Risk/study: uses `volatile callback_fn_t` to inhibit over-optimization and keep the interesting EH metadata.
