# Research: sources/bpf-next/tools/testing/selftests/ublk/test_loop_04.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_04.sh`
Purpose: filesystem smoke test for loop target with zero-copy enabled. Important symbols: `_add_ublk_dev -t loop -z` plus `_mkfs_mount_test`. Integration role: checks zero-copy mode stays compatible with normal filesystem operations. Risk: coverage is still limited to mountability, not stress.
