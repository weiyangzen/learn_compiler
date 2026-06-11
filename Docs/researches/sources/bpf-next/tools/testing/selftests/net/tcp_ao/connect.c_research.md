# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/connect.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/connect.c`
- Purpose: basic positive TCP-AO connectivity test with packet exchange and counter verification.
- Important symbols/config: uses `DEFAULT_TEST_PASSWORD`, `test_server_port`, `nr_packets=20`, and compares `TCPAOGood` netstat deltas plus per-socket AO counters.
- Core implementation: server listens, adds an AO key, accepts once, and runs `test_server_run()`. Client connects with the same key, snapshots netstat and AO counters, runs `test_client_verify()`, then asserts counter growth.
- Dependencies/integration: minimal consumer of `aolib`; acts as the baseline “happy path” against which more complex AO tests build.
- Risks/study notes: the server unconditionally ends with `test_fail("server served: %zd", bytes)`, so the visible pass/fail outcome relies on harness conventions elsewhere; this file is useful mainly for tracing the minimal API sequence for a successful AO session.
