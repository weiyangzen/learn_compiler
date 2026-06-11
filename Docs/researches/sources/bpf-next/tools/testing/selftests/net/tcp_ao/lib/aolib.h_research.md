# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/aolib.h

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/aolib.h`
- Purpose: central public helper API for TCP-AO selftests, wrapping namespace setup, routing, sockets, AO/MD5 setsockopt helpers, counters, tracing, synchronization, and repair utilities.
- Important symbols/config: test address macros (`TEST_SERVER_IP`, `TEST_CLIENT_IP`, `TEST_NETWORK`), default crypto settings (`DEFAULT_TEST_PASSWORD`, `DEFAULT_TEST_ALGO`), counter bitmasks (`TEST_CNT_*`), `fault_t`, `enum test_needs_kconfig`, and `union tcp_addr`.
- Core implementation: mostly inline convenience wrappers over out-of-line helpers, plus formatted reporting macros (`test_ok`, `test_fail`, `test_error`) that integrate with kselftest output. It also defines the type contracts for AO key/counter/repair/tracer subsystems.
- Dependencies/integration: included by all TCP-AO C tests and library files; depends on Linux TCP/AO UAPI structs and on external ksft-style message sinks (`__test_ok`, `__test_fail`, etc.).
- Risks/study notes: many semantics are hidden behind wrappers, so tracing a test often requires jumping from this header into `lib/*.c`. AF-specific behavior is compile-time via `IPV6_TEST`, which changes address sizes, prefixes, and helper types throughout the suite.
