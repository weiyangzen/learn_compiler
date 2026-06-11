# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/restore.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/restore.c`
- Purpose: validates that an established TCP-AO connection can be checkpointed and restored with TCP repair, and that corrupted AO repair state breaks the connection in expected ways.
- Important symbols/config: fixed workload `nr_packets = 20`, `msg_len = 100`, `quota = 2000`; `fault(type)` maps injected scenarios like wrong ISN or wrong SEQ-extension values.
- Flow: server uses `try_server_run()` to accept, exchange pre-restore traffic, then continue serving on the peer-restored connection; client uses `test_get_sk_checkpoint()` and `test_sk_restore()` to dump `struct tcp_sock_state` plus `struct tcp_ao_repair`, kill the old socket, restore onto a new socket, and resume traffic.
- Dependencies/integration: depends heavily on `aolib` repair helpers such as `test_enable_repair()`, `test_sock_checkpoint()`, `test_ao_checkpoint()`, `test_sock_restore()`, `test_ao_restore()`, and event expectation helpers like `trace_ao_event_expect()`.
- Verification: compares per-socket and netns counters before/after restore, checks `TCPAOGood`/`TCPAOBad`, and expects timeout/failure when `snt_isn`, `rcv_isn`, `snd_sne`, or `rcv_sne` are perturbed.
- Risks/study notes: comments explicitly say this is an over-simplified TCP repair path for `TCP_ESTABLISHED` only; counter expectations differ for send-vs-receive SNE corruption, so failures need to be read with the directionality in mind.
