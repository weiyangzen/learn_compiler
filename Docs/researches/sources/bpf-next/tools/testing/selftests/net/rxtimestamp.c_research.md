# Research: sources/bpf-next/tools/testing/selftests/net/rxtimestamp.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rxtimestamp.c`
- Purpose: user-space verifier for receive-side socket timestamp APIs across raw IP, UDP, and TCP over IPv4/IPv6 loopback.
- Important symbols/configuration: `options`, `tstamps`, `socket_type`, `test_case`, and `sof_flags` model socket options and expected control messages; `test_cases[]` enumerates combinations of `SO_TIMESTAMP`, `SO_TIMESTAMPNS`, and `SO_TIMESTAMPING`; `run_test_case()` builds sockets, configures them, sends `op_size` bytes, and checks ancillary data in `do_recv()`.
- Dependencies/integration: uses libc socket APIs, Linux timestamping headers (`linux/net_tstamp.h`, `linux/errqueue.h`), and `kselftest.h` for `ARRAY_SIZE`; wrapped by `rxtimestamp.sh` to run in a network namespace.
- Risks/study notes: assumes loopback hardware timestamps are absent; uses a fixed async delay after `setsockopt(SO_TIMESTAMPING)`; raw IPv4 cases expect an extra 20-byte IP header, which is a protocol-specific ABI detail worth preserving when modifying tests.
