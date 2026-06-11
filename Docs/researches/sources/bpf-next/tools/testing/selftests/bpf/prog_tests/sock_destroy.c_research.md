# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_destroy.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_destroy.c`
- Purpose: tests iterator-driven socket destruction for TCP/UDP client and server sockets.
- Important symbols/configuration: `start_iter_sockets()` attaches an iterator program and drains it; `test_tcp_client/server` and `test_udp_client/server` trigger traffic, run destruction iterators, and assert post-destroy syscall behavior and errno values.
- Dependencies: `sock_destroy_prog.skel.h`, `sock_destroy_prog_fail.skel.h`, `network_helpers.h`, cgroup attach for `sock_connect`, and netns setup with `ip netns`.
- Integration role: verifies that BPF iterators can identify and destroy target sockets and that resulting user-visible errors match expectations.
- Risks: errno expectations differ by protocol/state (`ECONNABORTED`, `ECONNRESET`, UDP override behavior), so these tests are sensitive to kernel socket teardown semantics.
- Study notes: the BPF side likely filters by `serv_port` from BSS for server destruction; the userspace harness explicitly seeds that field before iterator execution.
