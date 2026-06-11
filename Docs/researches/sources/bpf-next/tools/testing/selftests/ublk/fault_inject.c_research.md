# Research: sources/bpf-next/tools/testing/selftests/ublk/fault_inject.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/fault_inject.c`
Purpose: synthetic ublk target for failure-path tests, currently acting like a null block device with configurable completion delay or deliberate death during fetch. Important symbols: `fi_opts`, `ublk_fault_inject_tgt_init()`, `ublk_fault_inject_pre_fetch_io()` killing the process before tag 1 fetch completes, `ublk_fault_inject_queue_io()` using `io_uring_prep_timeout`, and long options `--delay_us`/`--die_during_fetch`. Dependencies/integration: plugs into the target ops table in `kublk.c` and is used heavily by recovery/teardown shell tests. Risks/study notes: behavior is intentionally hostile; `raise(SIGKILL)` makes cleanup kernel-driven and is meant to expose teardown corner cases.
