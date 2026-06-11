# Research: sources/bpf-next/tools/testing/selftests/tc-testing/TdcResults.py

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/TdcResults.py`
Purpose: in-memory result model plus TAP and xUnit formatting for tc test runs. Important symbols/config: `ResultState` enum, `TestResult` container, `TestSuiteReport` aggregation methods, and `format_tap()/format_xunit()`. Dependencies/integration: used by reporting-oriented plugins such as `valgrindPlugin.py`. Risks/study notes: `TestResult.add_steps()` has an apparent bug using undefined `step` instead of `newstep` for string input; formatting includes embedded command traces for failures.
