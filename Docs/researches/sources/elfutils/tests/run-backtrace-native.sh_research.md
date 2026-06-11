# Research: sources/elfutils/tests/run-backtrace-native.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-native.sh`
Purpose: standard live-process backtrace validation via `check_native backtrace-child`. It is the simplest wrapper in the backtrace family. Integration role is baseline native unwinding smoke coverage. Risk: debugging failures requires the helper and fixture, not this script.
