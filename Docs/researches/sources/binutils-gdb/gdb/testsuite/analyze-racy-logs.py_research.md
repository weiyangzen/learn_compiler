# Research: sources/binutils-gdb/gdb/testsuite/analyze-racy-logs.py

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/analyze-racy-logs.py`
Purpose: post-processes multiple `*.sum` files to report nondeterministic test outcomes. Important symbols: global `files_and_tests`, `ignore_relations = {"PASS": "KFAIL"}`, `sum_matcher`, and functions `parse_sum_line`, `read_sum_files`, `identify_racy_tests`; dependencies are only `re` and `sys`. Integration/risk/study: used by racy make targets when `RACY_ITER` is set; key risks are intentionally narrow parsing (`PASS|FAIL` families only), duplicate testcase-name disambiguation via `<<N>>`, and broad `except Exception` masking missing-state issues.
