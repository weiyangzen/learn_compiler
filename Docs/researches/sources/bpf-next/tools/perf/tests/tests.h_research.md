# Research: sources/bpf-next/tools/perf/tests/tests.h

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/tests.h`
Central header for the perf test framework. It defines `TEST_OK/FAIL/SKIP`, assertion macros, `struct test_case`/`struct test_suite`, suite declaration/definition macros, the architecture gate `BP_SIGNAL_IS_SUPPORTED`, workload declaration macros, and the long list of statically declared suites/workloads. Dependencies are `util/debug.h` and many later translation units that provide the declared suites. Integration role is foundational ABI for all C-side tests. Study note: shell tests use exit code `2` for skip, while C tests use `TEST_SKIP = -2`; harness code must translate between them.
