# Research: sources/elfutils/tests/run-backtrace-core-s390x.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-core-s390x.sh`
Purpose: wrapper for 64-bit s390x core unwinding via `check_core s390x`. It exists to bind the right fixture family into shared backtrace assertions. Integration role is coverage of s390x register/unwind conventions. Risk: all real semantics live outside this file.
