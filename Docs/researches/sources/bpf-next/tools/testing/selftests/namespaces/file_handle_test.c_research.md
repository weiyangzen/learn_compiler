# Research: sources/bpf-next/tools/testing/selftests/namespaces/file_handle_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/file_handle_test.c`
- Purpose: validates `name_to_handle_at()`/`open_by_handle_at()` for nsfs objects, both for direct reopening of namespace files and for user-namespace isolation rules.
- Important symbols/config: `FD_NSFS_ROOT`, `MAX_HANDLE_SZ`, `AT_EMPTY_PATH`, many per-namespace tests (`net`, `uts`, `ipc`, `pid`, `mnt`, `user`, `cgroup`, `time`) plus `nsfs_open_flags`.
- Dependencies/integration: relies on nsfs file-handle ABI, `/proc/self/ns/*`, unshare-based namespace creation, and kselftest macros. Isolation tests create new user namespaces, write `uid_map`/`gid_map`, then expect `ESTALE` reopening parent handles from a different user namespace.
- Risks/study notes: code is highly repetitive and stateful; mapping writes and some helper setup steps are only lightly checked. Several tests drop to `nobody`/`nogroup`, so correctness assumes per-test process isolation from the harness.
