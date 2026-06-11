# Research: sources/elfutils/tests/run-strip-test9.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-strip-test9.sh`
Purpose: x32 stripped-only wrapper using `testfile-x32` and `testfile-x32-s`. It checks x32 handling without a separate debuginfo reference file. Risk/study note: when x32 regressions differ between stripped-only and split-debug flows, compare this wrapper against `run-strip-test10.sh`.
