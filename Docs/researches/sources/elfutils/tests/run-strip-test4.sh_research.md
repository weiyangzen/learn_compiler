# Research: sources/elfutils/tests/run-strip-test4.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-strip-test4.sh`
Purpose: wrapper for a case with separate debuginfo, using `testfile11`, `testfile37`, and `testfile37.debug`. It exercises the base harness path that compares both stripped and debug outputs and round-trips via `unstrip`. Study note: this is the first wrapper in the group that activates the `debugfile` branch in `run-strip-test.sh`.
