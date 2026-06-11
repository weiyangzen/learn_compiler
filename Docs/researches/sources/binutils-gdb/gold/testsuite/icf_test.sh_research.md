# Research: sources/binutils-gdb/gold/testsuite/icf_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_test.sh`
Purpose: validates positive fold evidence in the linker map. `check()` scans for one matching `.text.*(folded_func|kept_func)` entry in kept sections and one in discarded sections; integration is map-file-based proof of folding. Risk/study: it proves section folding, not merely symbol-address aliasing.
