# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/assign_reuse.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/assign_reuse.c`
Integration test for assigning sockets from TC context to reuseport selection logic. It attaches a TC program, configures reuseport BPF programs that drop or accept, exercises IPv4/IPv6 TCP/UDP echo paths in a dedicated netns, and verifies observed socket cookies. Dependencies include `test_assign_reuse.skel.h`, network helper infrastructure, TC attach APIs, and netns setup/cleanup. Risks are heavy environmental assumptions: loopback in a new netns, reuseport behavior, and TC hook creation must all work consistently.
