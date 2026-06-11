# Research: sources/binutils-gdb/gold/testsuite/icf_preemptible_functions_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_preemptible_functions_test.cc`
Purpose: tests ICF on call graphs that differ only by potentially preemptible callees. `foo()` calls `zap()`, `bar()` calls `zip()`, while `zap`/`zip` have identical bodies; integration is that `foo` and `bar` must stay distinct because preemption can change semantics. Study note: this encodes a subtle linker correctness rule beyond byte-identical code.
