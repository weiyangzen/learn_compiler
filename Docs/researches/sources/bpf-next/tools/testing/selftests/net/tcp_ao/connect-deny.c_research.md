# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/connect-deny.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/connect-deny.c`
- Purpose: negative matrix for TCP-AO connection establishment, covering absent AO, wrong password, wrong IDs, address mismatch, prefix matching, and expected counter/tracepoint behavior.
- Important symbols/config: `test_add_key_maclen()` exposes custom `maclen`; `try_accept()` and `try_connect()` coordinate server/client outcomes using `sk_pair` and `fault_t` expectations such as `FAULT_TIMEOUT` and `FAULT_KEYREJECT`.
- Core implementation: server creates a listening socket and conditionally installs AO keys, then checks accept behavior and socket/netns counters; client mirrors scenarios and additionally registers expected trace events via `trace_ao_event_expect()` / `trace_hash_event_expect()`.
- Dependencies/integration: tightly coupled to `aolib` socket, tracing, counter, and synchronization helpers. Compile-time AF selection comes from the Makefile-generated `_ipv4` / `_ipv6` targets.
- Risks/study notes: correctness depends on synchronized dual-thread progression and on kernel tracepoints/counters matching expected semantics; some cases intentionally treat timeout or refusal as equivalent acceptable denial modes.
