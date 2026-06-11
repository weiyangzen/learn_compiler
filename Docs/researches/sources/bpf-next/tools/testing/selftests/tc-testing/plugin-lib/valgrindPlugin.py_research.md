# Research: sources/bpf-next/tools/testing/selftests/tc-testing/plugin-lib/valgrindPlugin.py

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/plugin-lib/valgrindPlugin.py`
Purpose: optional plugin that reruns command-under-test under Valgrind semantics and emits separate memory-check results. Important symbols/config: `--valgrind` CLI flag, `adjust_command()` prepending valgrind options and per-test log file, `post_execute()` parsing leak/error summaries into a `TestResult`, and internal `TestSuiteReport`. Dependencies/integration: relies on `ENVIR['VALGRIND_BIN']`, regex parsing of `vgnd-*.log`, and the reporting model in `TdcResults.py`. Risks/study notes: there are visible bugs/typos in `pre_suite` (`testist`, `testlist`) that would break that path; log-file naming also assumes non-concurrent execution in a shared directory.
