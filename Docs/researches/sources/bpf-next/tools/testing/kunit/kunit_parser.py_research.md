# Research: sources/bpf-next/tools/testing/kunit/kunit_parser.py

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/kunit/kunit_parser.py`
- Purpose: recursive KTAP/TAP parser plus formatted incremental printer for KUnit output.
- Important symbols: `Test`, `TestStatus`, `TestCounts`, `LineStream`, regexes for KTAP/TAP headers and result lines, parsing functions `extract_tap_lines`, `parse_run_tests`, `parse_test`, `parse_test_result`, and presentation helpers `print_test`, `print_summary_line`.
- Dependencies/integration: used by `kunit.py` both for live parsed display and for building the tree later consumed by `kunit_json.py`.
- Integration role: turns raw kernel console output into structured nested test results while still emitting human-readable progress and summaries.
- Risks: parser is regex- and format-driven, so malformed or noisy output can become `FAILURE_TO_PARSE_TESTS`, `NO_TESTS`, or crash classification. End-of-output detection is tied to specific markers (`List of all partitions`, VFS panic, `reboot: System halted`).
- Study notes: the model distinguishes parser errors (`counts.errors`) from test failures/crashes; `bubble_up_test_results()` aggregates leaf counts upward, and `_summarize_failed_tests()` only emits a compressed failure list when total tests are high but failures remain under an arbitrary threshold.
