# Research: sources/bpf-next/tools/testing/selftests/ublk/test_loop_05.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_05.sh`
Purpose: loop-target fio verification with two hardware queues. Important symbols: `_add_ublk_dev -q 2 -t loop`. Integration role: baseline multiqueue coverage for the loop backend. Study note: useful when isolating queue-scaling regressions from copy-mode regressions.
