# Research: sources/bpf-next/tools/testing/selftests/net/bind_timewait.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bind_timewait.c`
Kselftest ensuring rebinding to a port in TIME_WAIT fails with `EADDRINUSE`. `create_timewait_socket()` establishes and tears down a loopback TCP connection, then the test attempts a fresh bind on the same local address (loopback or wildcard variant). Dependencies are minimal AF_INET stream socket APIs. This is a focused kernel socket-state ABI test.
