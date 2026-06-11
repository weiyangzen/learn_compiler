# Research: sources/bpf-next/tools/testing/selftests/filesystems/kernfs_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/kernfs_test.c`
Purpose: verifies kernfs xattr behavior on a read-only sysfs file that should never carry xattrs.

Important symbols/configuration: two tests, `kernfs_listxattr` expecting `0` size and `kernfs_getxattr` expecting `ENODATA`, both on `/sys/kernel/warn_count`.

Dependencies/integration: `kselftest_harness.h`, `wrappers.h`, and xattr syscalls against sysfs. This is a small correctness test for kernfs attribute plumbing.

Risks/study notes: it relies on `/sys/kernel/warn_count` existing and remaining inherently xattr-free; the test is intentionally narrow.
