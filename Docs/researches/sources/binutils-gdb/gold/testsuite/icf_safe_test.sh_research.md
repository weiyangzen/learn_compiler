# Research: sources/binutils-gdb/gold/testsuite/icf_safe_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_safe_test.sh`
Purpose: oracle for safe ICF on the non-PIE executable. It matches map-file evidence for folding and nm-style address separation for `kept_func_3`; integration mirrors the PIE script with the same architecture exceptions. Risk/study: correctness depends on map-file formatting and section naming conventions like `.text.<mangled>`.
