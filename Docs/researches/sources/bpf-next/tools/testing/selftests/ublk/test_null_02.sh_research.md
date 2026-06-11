# Research: sources/bpf-next/tools/testing/selftests/ublk/test_null_02.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_null_02.sh`
Purpose: null-target basic I/O test with zero-copy enabled. Important symbols: `_add_ublk_dev -t null -z`. Integration role: validates the NOP-based zero-copy emulation path in `null.c`. Risk: workload checks only process exit status, not data semantics.
