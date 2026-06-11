# Research: sources/bpf-next/tools/testing/selftests/filesystems/xattr/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/xattr/Makefile`
Purpose: build rules for socket/xattr filesystem selftests.

Important symbols/configuration: builds `xattr_socket_test`, `xattr_sockfs_test`, `xattr_socket_types_test`; only kernel header include path is added.

Dependencies: `../../lib.mk`.

Integration role: groups three complementary xattr-on-socket test binaries.

Risks: no extra libraries; runtime feature support is the main variable, not build complexity.

Study notes: mapping is straightforward: path-based Unix sockets, generic sockfs sockets, and cross-socket-family coverage.
