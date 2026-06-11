# Research: sources/bpf-next/tools/testing/vsock/vsock_test.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/vsock_test.c`
- Purpose: main AF_VSOCK functional regression suite covering stream/seqpacket semantics, socket options, queue accounting, transport bugs, linger/shutdown, MSG_PEEK, invalid buffers, zerocopy subtests, and specific historical bug reproducers.
- Important symbols: large `test_cases[]` table and many focused client/server test functions such as `test_stream_multiconn_*`, `test_seqpacket_msg_bounds_*`, `test_stream_transport_uaf_client`, `test_stream_transport_change_*`, `test_stream_tx_credit_bounds_*`.
- Dependencies: shared harness modules plus zerocopy helpers from `vsock_test_zerocopy.h`; many Linux-specific ABIs (`SIOCOUTQ`, `SIOCINQ`, `SO_LINGER`, `SO_RCVLOWAT`, transport-specific behavior).
- Integration role: primary executable for validating vsock kernel behavior end-to-end across host/guest peers.
- Risks: several tests intentionally depend on implementation details or race windows, documented in comments; these may become flaky or stale as kernel internals evolve.
- Study notes: the suite mixes correctness tests, ABI tests, and bug-trigger tests. The transport-release/transport-change cases are especially useful for security/stability archaeology because they encode prior UAF/null-deref scenarios.
