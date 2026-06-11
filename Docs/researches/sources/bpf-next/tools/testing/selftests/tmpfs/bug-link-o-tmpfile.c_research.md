# Research: sources/bpf-next/tools/testing/selftests/tmpfs/bug-link-o-tmpfile.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tmpfs/bug-link-o-tmpfile.c`
Purpose: regression test for tmpfs inode accounting when an `O_TMPFILE` inode is later linked with `linkat(AT_EMPTY_PATH)`. Important symbols: private mount namespace setup via `unshare(CLONE_NEWNS)`, remounting `/` private, mounting tmpfs on `/tmp` with `nr_inodes=3`, then creating/linking two tmpfiles. Dependencies/integration: requires root, mount namespace support, tmpfs, and kselftest reporting APIs. Risks/study notes: it repurposes `/tmp` inside a private mount namespace, and success is inferred from the second `openat(O_TMPFILE)` still succeeding under a very tight inode limit.
