# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcpnotify_kern.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcpnotify_kern.c`
- Purpose/integration: `sockops` retransmission notification test that updates a result map and emits perf events when retransmit callbacks fire.
- Key symbols/deps/risks: `global_map`, `perf_event_map`, `bpf_testcb()`, and emitted `struct tcp_notifier msg`. The program filters by `TESTPORT` and enables retrans/RTO callbacks on connection events; on retransmit it copies-and-updates map state, then publishes a fixed perf payload.
