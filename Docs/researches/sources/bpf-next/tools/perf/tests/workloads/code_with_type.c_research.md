# Research: sources/bpf-next/tools/perf/tests/workloads/code_with_type.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/code_with_type.c`
Purpose: C-side harness for a mixed-language workload that repeatedly calls Rust code while a signal/alarm controls runtime. Important symbols are `extern void test_rs(uint count)`, `done`, `sighandler`, and `code_with_type`; dependencies are POSIX signals, `pthread_setname_np`, and the Rust object providing `test_rs`. Study note: comments clarify the split of responsibility, with signal handling intentionally kept in C because Rust stdlib signal handling is avoided.
