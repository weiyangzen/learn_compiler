# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/arg_parsing.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/arg_parsing.c`
Unit tests for test harness argument parsing rather than BPF runtime behavior. It validates `parse_test_list()` and `parse_test_list_file()` semantics, including duplicate merging, wildcard wrapping for non-exact mode, subtest aggregation, comments, whitespace trimming, and missing trailing newline handling. Dependencies are `testing_helpers.h` parser APIs and temporary file I/O. Risk is test-local memory management correctness, handled by `free_test_filter_set()`.
