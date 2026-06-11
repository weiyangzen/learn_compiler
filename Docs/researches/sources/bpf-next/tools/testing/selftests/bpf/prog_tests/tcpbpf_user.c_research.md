# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcpbpf_user.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcpbpf_user.c`
- Purpose: functional test for a sockops/cgroup TCP BPF program collecting global counters and exercising callback return paths.
- Important symbols/config: `verify_result()` checks event bitmask, byte counters, segment counters, listen/close counts, sync save state, and window clamp values; `run_test()` sends 1000 bytes client->server and 500 bytes back, then orderly shuts down both ends.
- Dependencies: `test_tcpbpf_kern.skel.h`, `test_tcpbpf.h`, `network_helpers.h`, cgroup attach to `/tcpbpf-user-test`.
- Integration role: validates that the kernel-side BPF program sees expected sockops events over a realistic connection lifecycle and mutates shared BSS globals accordingly.
- Risks: assertions encode exact aggregate counts, so kernel behavior changes in sockops accounting could break the test; all semantics live in the BPF program, not this harness.
- Study notes: the event bitmask is the key summary of callback coverage; the shutdown order is chosen specifically so `bytes_received` and `bytes_acked` stabilize predictably.
