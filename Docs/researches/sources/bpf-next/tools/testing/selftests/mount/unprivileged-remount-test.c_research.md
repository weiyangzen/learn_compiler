# Research: sources/bpf-next/tools/testing/selftests/mount/unprivileged-remount-test.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mount/unprivileged-remount-test.c`
- Purpose: tests which mount flags can be preserved or changed via unprivileged remounts inside nested user/mount namespaces, plus a bind-remount case for privileged mounts.
- Important symbols/config: namespace/file-writing helpers mirror the nosymfollow test; `read_mnt_flags()` maps `statvfs` flags back to `MS_*`; `test_unpriv_remount()` is the core child-process scenario; `main()` enumerates readonly, nosuid, noexec, and atime-mode combinations.
- Dependencies/integration: built/run by the mount selftests makefile and wrapper script; relies on `ramfs`, `devpts`, bind mounts, `statvfs`, and user namespace privilege transitions.
- Risks/study notes: every check is fail-fast via `die()`, so the first unexpected remount behavior aborts the whole program; the test assumes `/tmp` and `/dev` are usable mount targets/sources in the current environment.
