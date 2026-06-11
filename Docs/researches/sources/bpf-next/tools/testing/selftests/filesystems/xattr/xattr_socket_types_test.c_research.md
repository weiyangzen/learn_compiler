# Research: sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_socket_types_test.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_socket_types_test.c`
Purpose: checks fd-based xattrs on sockets from multiple families and on abstract AF_UNIX sockets.

Important symbols/configuration: variants for `AF_INET`, `AF_INET6`, `AF_NETLINK`, `AF_PACKET`; `set_get_list_remove` uses `fsetxattr`/`fgetxattr`/`flistxattr`/`fremovexattr`; separate fixture binds an abstract namespace AF_UNIX socket and verifies fd-based xattr access.

Dependencies: socket APIs, xattr syscalls, `linux/netlink.h`, `kselftest_harness.h`.

Integration role: demonstrates that sockfs-backed socket inodes, regardless of address family, expose xattrs through fd APIs.

Risks: some socket families may require capabilities or be unsupported, so setup skips on `EAFNOSUPPORT`/`EPERM`/`EACCES`. Abstract socket coverage is AF_UNIX-specific and fd-only.

Study notes: useful contrast with `xattr_socket_test.c`: path-based vs pure sockfs inodes.
