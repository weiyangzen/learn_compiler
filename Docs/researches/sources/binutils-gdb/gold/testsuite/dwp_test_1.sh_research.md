# Research: sources/binutils-gdb/gold/testsuite/dwp_test_1.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/dwp_test_1.sh`
DWP output checker ensuring the merged `.debug_info.dwo` contains the expected counts of compile units, type units, and names like `C1`, `C2`, `C3`, and `testcase*`. It is count-based rather than location-based, which makes it more robust than many dump greps.
