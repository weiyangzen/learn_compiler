# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/unix_connect.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/unix_connect.c`
Tests namespace interactions for pathname vs abstract AF_UNIX sockets. Variants combine `SOCK_STREAM`/`SOCK_DGRAM`, pathname/abstract addresses, and optional `CLONE_NEWNET`, asserting that pathname sockets remain reachable across netns changes while abstract sockets in a new netns fail with `ECONNREFUSED`. Dependencies are plain AF_UNIX bind/listen/connect and `unshare()`. This is effectively an ABI test for address scoping rules.
