# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stripe_02.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stripe_02.sh`
Purpose: filesystem smoke test for stripe target via `_mkfs_mount_test`. Important flow: create two 256 MiB backfiles, add stripe device, format/mount/unmount it. Integration role: ensures stripe target is usable by a filesystem, not only raw fio. Risks/study notes: narrower than verify tests because it checks mountability more than sustained integrity.
