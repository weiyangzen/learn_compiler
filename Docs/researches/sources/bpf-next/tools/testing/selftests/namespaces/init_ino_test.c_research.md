# Research: sources/bpf-next/tools/testing/selftests/namespaces/init_ino_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/init_ino_test.c`
- Purpose: checks that `/proc/1/ns/*` inode numbers match the exported init-namespace constants from `linux/nsfs.h`.
- Important symbols/config: `struct ns_info namespaces[]` pairs names/paths with `IPC_NS_INIT_INO`, `UTS_NS_INIT_INO`, `USER_NS_INIT_INO`, `PID_NS_INIT_INO`, `CGROUP_NS_INIT_INO`, `TIME_NS_INIT_INO`, `NET_NS_INIT_INO`, `MNT_NS_INIT_INO`.
- Dependencies/integration: uses plain `stat()` on procfs namespace symlinks/files and reports through `kselftest_harness`.
- Risks/study notes: strict ABI check on inode constants; unavailable namespaces are skipped only on `ENOENT`. The unusual `ASSERT_*` formatting is worth reading alongside harness macro definitions when studying control flow.
