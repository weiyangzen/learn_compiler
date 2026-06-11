# Research: sources/bpf-next/tools/testing/selftests/ublk/test_loop_03.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_03.sh`
Purpose: write/verify test for loop target in zero-copy mode. Important symbols: `_add_ublk_dev -t loop -z`. Integration role: validates `file_backed.c` zero-copy path with fio data verification. Study note: same workload as `test_loop_01.sh`, but through the buffer registration path.
