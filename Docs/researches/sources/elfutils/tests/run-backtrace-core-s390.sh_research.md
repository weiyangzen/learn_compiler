# Research: sources/elfutils/tests/run-backtrace-core-s390.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-core-s390.sh`
Purpose: wrapper around `check_core s390` for 31/32-bit s390 core backtraces. Dependency surface is minimal: `backtrace-subr.sh` plus prerecorded fixtures. Integration role is architecture-specific regression coverage for libdwfl stack walking. Risk: no inline expectations, so study should move to the helper when behavior matters.
