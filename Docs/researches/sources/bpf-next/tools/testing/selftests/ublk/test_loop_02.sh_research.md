# Research: sources/bpf-next/tools/testing/selftests/ublk/test_loop_02.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_02.sh`
Purpose: loop-target filesystem smoke test via mkfs, mount, and umount. Important symbols: `_mkfs_mount_test /dev/ublkb<id>`. Integration role: verifies the loop target is usable as a filesystem block device. Risk: only ext4 is exercised here.
