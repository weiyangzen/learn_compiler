# Research: sources/bpf-next/tools/perf/tests/tests-scripts.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/tests-scripts.c`
Discovers shell tests on disk and exposes them as dynamic perf test suites. Key functions are `shell_tests__dir_fd` for locating the `tests/shell` directory, `shell_test__description` for extracting the human description from the second line of a script, `append_script`/`append_scripts_in_dir` for recursive suite construction, and `shell_test__run` for executing scripts with optional `-v`. Dependencies are filesystem traversal (`scandirat`, `openat`, `/proc/self/exe`), perf’s `test_suite` structures, and executable `.sh` files. Integration role is the bridge between shell tests and the C test harness. Risks/study notes: directory discovery supports in-tree, nearby executable, and installed layouts; descriptions ending with ` (exclusive)` are parsed to set the testcase exclusive bit.
