# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/rst.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/rst.c`
- Purpose: checks that both active and passive TCP resets carry valid TCP-AO signatures, using separate kernel code paths.
- Important symbols/config: `quota = 1000`, `packet_sz = 100`, `backlog = 0` to force a single queued connection; `close_forced()` uses `SO_LINGER {1,0}` to trigger abortive close.
- Active-RST path: `test_server_active_rst()` closes a listening socket with queued connections and validates AO counters; `test_client_active_rst()` opens three clients to cover accepted, accept-queued, and request-sock-queued cases, then inspects `SO_ERROR` for `ECONNRESET`.
- Passive-RST path: `test_client_passive_rst()` checkpoints client state, waits for server close/TIME-WAIT transition, corrupts `img.out.seq`, restores the socket, and expects a passive reset on further data; `test_server_passive_rst()` provides the server side and counter snapshots.
- Dependencies/integration: uses AO repair helpers, `netstat_read()`, traffic helpers, and barrier synchronization between server/client phases.
- Risks/study notes: passive reset logic is intentionally timing-sensitive and includes a `sleep(TEST_RETRANSMIT_SEC)` workaround; the source documents this as “ugly and dirty,” so flakes are most likely around FIN/ACK ordering and TIME-WAIT state timing.
