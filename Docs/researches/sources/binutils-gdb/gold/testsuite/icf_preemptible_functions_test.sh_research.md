# Research: sources/binutils-gdb/gold/testsuite/icf_preemptible_functions_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_preemptible_functions_test.sh`
Purpose: oracle ensuring `foo` and `bar` were not folded. It compares addresses of mangled `_Z3foov` and `_Z3barv` in `icf_preemptible_functions_test.stdout`; integration is disassembly/nm output validation for C++ names. Risk/study: ABI-specific mangled names tie it to Itanium C++ ABI.
