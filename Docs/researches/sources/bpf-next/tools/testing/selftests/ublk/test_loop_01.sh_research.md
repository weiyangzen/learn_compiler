# Research: sources/bpf-next/tools/testing/selftests/ublk/test_loop_01.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_01.sh`
Purpose: basic loop-target write/verify workload using fio. Important symbols: `_create_backfile`, `_add_ublk_dev -t loop`, and `_run_fio_verify_io`. Integration role: baseline functional test for the file-backed target. Study note: this is the simplest correctness test for normal buffered data path.
