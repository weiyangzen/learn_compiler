# Research: sources/bpf-next/tools/testing/selftests/ublk/test_generic_12.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_12.sh`
Purpose: verifies `--per_io_tasks` spreads imbalanced I/O across all server threads, using bpftrace to count activity per TID. Important symbols: `NTHREADS=6`, `_add_ublk_dev -t null -q 4 -d 16 --nthreads $NTHREADS --per_io_tasks`, `trace/count_ios_per_tid.bt`, and a CPU-pinned fio workload. Integration role: checks the alternate fetch submission policy in `kublk.c`. Risk: it only asserts every thread handled some I/O, not fairness.
