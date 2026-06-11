# Research: sources/bpf-next/tools/testing/selftests/ublk/test_recover_03.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_recover_03.sh`
Purpose: tests quiesce-based recovery rather than hard daemon death, across null, loop, and stripe targets. Important symbols: `_have_feature "QUIESCE"`, `run_io_and_recover ... "quiesce_dev"`, and variants with `-i 1`. Integration role: covers `UBLK_U_CMD_QUIESCE_DEV` and resumed service semantics. Study note: no batch or zero-copy variants here; scope is quiesce state machine correctness.
