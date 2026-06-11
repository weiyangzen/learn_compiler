# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_synproxy.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_synproxy.c`
- Purpose: functional test for the `xdp_synproxy` userspace controller and associated XDP/TC synproxy behavior inside a namespace.
- Important symbols/config: `test_synproxy()` sets up a veth pair and iptables SYNPROXY rules, disables TX checksum offload, runs the `xdp_synproxy` CLI in XDP or TC mode, establishes a TCP connection, then reruns the CLI to verify the generated SYNACK count increments from 0 to 1.
- Dependencies/integration: depends on external binaries/scripts (`xdp_synproxy`, `xdp_dummy.bpf.o`), iptables-legacy, ethtool, and namespace helpers; TC mode also scrapes the attached TC filter output to extract a program ID.
- Risks/study notes: heavily environment-dependent; the escaping/comparison helpers exist because command output is part of the test oracle. It is an integration test for the whole synproxy stack, not just a BPF object.
