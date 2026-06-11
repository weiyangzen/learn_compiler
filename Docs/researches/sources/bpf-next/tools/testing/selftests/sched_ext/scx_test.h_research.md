# Research: sources/bpf-next/tools/testing/selftests/sched_ext/scx_test.h

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/scx_test.h`
Purpose: shared mini-framework for sched_ext userspace tests. Important symbols: `enum scx_test_status`, `struct scx_test`, `REGISTER_SCX_TEST`, assertion/failure macros, and enum-reading helpers `SCX_ECODE_VAL`/`SCX_KIND_VAL`. Dependencies/integration: builds on `scx/common.h` and `scx/compat.h`; tests rely on constructor registration into `runner.c`. Study note: macros cast compared values to `u64`, so negative-value diagnostics are not especially pretty but are consistent across tests.
