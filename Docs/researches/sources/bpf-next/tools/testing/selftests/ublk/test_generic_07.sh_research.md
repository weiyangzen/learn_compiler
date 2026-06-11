# Research: sources/bpf-next/tools/testing/selftests/ublk/test_generic_07.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_07.sh`
Purpose: validates `UBLK_F_NEED_GET_DATA` with the loop target under fio verification and filesystem mount/unmount. Important symbols: `_add_ublk_dev -t loop -q 2 -g`, `_run_fio_verify_io`, and `_mkfs_mount_test`. Integration role: covers the `UBLK_IO_RES_NEED_GET_DATA` branch in `kublk.c`. Study note: combines data-path correctness and basic filesystem behavior in one script.
