# Research: sources/bpf-next/kernel/crash_core_test.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/crash_core_test.c`
Purpose: KUnit coverage for `crash_exclude_mem_range()`, especially single-range geometry cases and regressions from prior bugs.

Important symbols/configuration:
- Helpers: `create_crash_mem()`, `assert_ranges_equal()`, `run_exclude_test_case()`.
- Data-driven suites: `exclude_single_range_test_data[]` and `exclude_range_regression_test_data[]`.
- Registered as `crash_exclude_mem_range_tests` via `kunit_test_suite()`.

Dependencies/integration:
- Depends on `struct crash_mem`, `struct range`, and the in-place mutation contract of `crash_exclude_mem_range()`.
- Uses KUnit allocation/assert macros and compound-literal expected ranges.

Risks:
- Error-path assertions only validate return code and unchanged `nr_ranges`, not partial content.
- The test runner logs each case but stops the enclosing test on first failing `KUNIT_ASSERT`, so later cases in the same function are skipped after a failure.

Study notes:
- The “single excluded range vs single existing range” matrix is a compact specification for the algorithm’s boundary behavior.
- Regression case `2.2` is especially useful for understanding split/ENOMEM expectations.
