# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_fields.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_fields.c`
- Purpose: validates reading many `bpf_sock` and `bpf_tcp_sock` fields from cgroup egress/ingress programs and updates to socket local storage with spin locks.
- Important symbols/configuration: `check_result()` inspects BSS snapshots of listen/server/client sockets and TCP stats; `init_sk_storage()` seeds two storage maps; `serial_test_sock_fields()` creates dedicated netns and parent/child cgroups and attaches three programs.
- Dependencies: `test_sock_fields.skel.h`, libbpf map APIs, cgroup helpers, `network_helpers.h`, netns creation via `unshare(CLONE_NEWNET)`, and IPv6 loopback TCP traffic.
- Integration role: integration test for socket field visibility, cgroup ID capture, and storage-map mutation from BPF networking hooks.
- Risks: many assertions rely on exact TCP accounting and state values after a controlled exchange; this can be noisy across kernel behavior changes.
- Study notes: the `linum_map` checks expose BPF-side failure locations indirectly, which is useful when a helper access fails inside the BPF program.
