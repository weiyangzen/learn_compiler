# Research: sources/bpf-next/tools/testing/vsock/vsock_perf.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/vsock_perf.c`
- Purpose: standalone throughput benchmark for AF_VSOCK stream sockets, with optional MSG_ZEROCOPY.
- Important symbols/config: tunables `buf_size_bytes`, `vsock_buf_bytes`, `port`, `zerocopy`; helpers `memparse()`, `vsock_increase_buf_size()`, `run_receiver()`, `run_sender()`.
- Dependencies: raw socket APIs, polling, `msg_zerocopy_common`, socket buffer size options `SO_VM_SOCKETS_BUFFER_*`.
- Integration role: performance/benchmark tool, separate from pass/fail regression tests.
- Risks: `current_nsec()` returns `time_t`, which may be narrower than nanosecond timestamps on some ABIs; sender waits for one completion per send and therefore measures a specific synchronous zerocopy pattern, not peak pipelined throughput.
- Study notes: receiver reports both wall-clock throughput and cumulative time spent inside `read()`.
