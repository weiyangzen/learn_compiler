# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_bdev.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_bdev.c`
Purpose: BPF LSM tracker for block-device integrity events associated with dm-verity. `verity_devices` stores flags per `bd_dev`; sleepable `bdev_setintegrity` records roothash/sign-valid data and intentionally calls `bpf_copy_from_user()` to prove sleepable-helper allowance, `bdev_free_security` deletes state, and `bdev_alloc_security` increments `alloc_count`. Risk focus is correct event correlation by `bd_dev` and hook sleepability.
