# Research: sources/elfutils/tests/run-get-units-invalid.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-get-units-invalid.sh`
Purpose: smoke-tests `get-units-invalid` against several fixture classes to ensure invalid/special DWARF unit handling does not fail.

Important symbols/configuration: sequential `testrun` invocations on `testfile-debug-types`, DWZ multi-file setup, PPC64 debug file, DWARF4/5 files, and `testrun_on_self`.

Dependencies/integration: relies on `get-units-invalid`, diverse prebuilt fixtures, and test harness helpers. It is a non-golden-output stability test.

Risks/study notes: because there is no expected stdout block, the signal is exit status only. Useful as a broad crash/regression guard for malformed or unusual unit layouts.
