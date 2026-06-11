# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/udp_limit.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/udp_limit.c`
- Purpose: verifies a cgroup BPF policy that limits each cgroup to one UDP socket at a time.
- Important symbols: `test_udp_limit()`, `test__join_cgroup("/udp_limit")`, `skel->links.sock`, `skel->links.sock_release`, and BSS counters `invocations` / `in_use`.
- Dependencies: `udp_limit.skel.h`, cgroup attach APIs, standard UDP socket syscalls.
- Integration role: end-to-end behavioral test of cgroup socket-create and socket-release hooks.
- Risks: simple but stateful; failing to close fds would change later assertions.
- Study notes: the assertion on `invocations == 4` is effectively the behavioral trace for the open/fail/close/reopen sequence.
