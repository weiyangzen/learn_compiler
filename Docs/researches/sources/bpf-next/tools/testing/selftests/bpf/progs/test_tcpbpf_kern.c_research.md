# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcpbpf_kern.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcpbpf_kern.c`
- Purpose/integration: general `sockops` regression test for field reads, inline assembly access patterns, callback flag setting, TCP saved SYN retrieval, socket options, and connection-close stats capture.
- Key symbols/deps/risks: global struct `tcpbpf_globals global`, helper `get_tp_window_clamp()`, and main program `bpf_testcb()`. Several inline asm blocks intentionally read `bpf_sock_ops` fields via raw offsets, making this sensitive to expected BTF/layout contracts used by the test harness.
