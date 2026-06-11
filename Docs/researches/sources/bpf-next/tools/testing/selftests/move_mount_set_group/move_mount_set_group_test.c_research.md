# Research: sources/bpf-next/tools/testing/selftests/move_mount_set_group/move_mount_set_group_test.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/move_mount_set_group/move_mount_set_group_test.c`
- Purpose: validates `move_mount()` with `MOVE_MOUNT_SET_GROUP`, especially propagation-group semantics across nested user/mount namespaces.
- Important symbols/config: namespace helpers reused from mount_setattr patterns; `move_mount_set_group_supported()` feature-probes by constructing a shared bind setup; fixture `move_mount_set_group`; `get_nestedns_mount_cb()` captures userns/mntns/mount fds from cloned children; `complex_sharing_copying` checks that moving a mount with set-group semantics yields a shared mount in the target namespace.
- Dependencies/integration: uses `kselftest_harness.h`, raw `__NR_move_mount`, `setns`, cloned helper processes, and tmpfs mounts under `/tmp`.
- Risks/study notes: support detection itself mutates `/tmp` and returns a tri-state (`-1` error, `0` unsupported, `1` supported); correctness depends on cross-namespace fd handoff via `CLONE_VFORK | CLONE_VM | CLONE_FILES`.
