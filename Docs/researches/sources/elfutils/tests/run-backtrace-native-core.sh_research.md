# Research: sources/elfutils/tests/run-backtrace-native-core.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-native-core.sh`
Purpose: standard native-core backtrace validation via `check_native_core backtrace-child`. It binds the generic helper to the normal test child binary. Integration role is baseline core replay coverage without architecture suffix indirection. Risk: all interesting assertions are centralized elsewhere.
