# Research: sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_socket_test.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_socket_test.c`
Purpose: validates xattr operations on path-bound Unix domain sockets whose inode lives on the backing filesystem.

Important symbols/configuration: variants across `SOCK_STREAM`, `SOCK_DGRAM`, `SOCK_SEQPACKET`; tests cover set/get/list/remove, persistence after socket close, update semantics, `XATTR_CREATE`/`XATTR_REPLACE`, multiple attrs, empty values, size queries, buffer-too-small, large values, `l*xattr`, and limited `trusted.*` coverage with capability-sensitive skip logic.

Dependencies: filesystem xattr syscalls, `kselftest_harness.h`.

Integration role: confirms that bound AF_UNIX socket inodes behave like ordinary filesystem inodes for xattr purposes.

Risks: assumes `/tmp` backing fs supports `user.*` xattrs; trusted namespace behavior depends on capabilities and filesystem policy. `strncpy` into `sun_path` is safe here but still a fixed-size path contract.

Study notes: the trusted tests intentionally accept either `ENODATA` or `EPERM` for unprivileged reads, reflecting differing kernel/filesystem policy points.
