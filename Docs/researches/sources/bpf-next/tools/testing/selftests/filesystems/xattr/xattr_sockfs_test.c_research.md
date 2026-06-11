# Research: sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_sockfs_test.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_sockfs_test.c`
Purpose: thorough xattr behavior and limit enforcement tests for sockfs socket inodes.

Important symbols/configuration: tests `user.*` set/get/list/remove/update semantics, `system.sockprotoname` visibility in lists, per-inode count limit `SIMPLE_XATTR_MAX_NR = 128`, total size limit `SIMPLE_XATTR_MAX_SIZE = 128 KiB`, and independence across two sockets.

Dependencies: xattr fd APIs, `kselftest_harness.h`.

Integration role: encodes expected sockfs xattr policy, including explicit resource limits and reserved system xattr presence.

Risks: hardcodes current kernel limits from `include/linux/xattr.h`; if kernel limits change, tests will need updates. `XATTR_SIZE_MAX` fallback may differ from system headers on unusual environments.

Study notes: the limit tests are the most ABI-relevant part; they assert ENOSPC behavior for both count and aggregate-size exhaustion.
