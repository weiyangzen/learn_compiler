# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_features.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_features.c`
- Purpose: functional XDP feature test suite for echo-packet recognition, action accounting, redirects through CPU/dev maps, XDP exception tracepoints, and TX MAC swapping.
- Key symbols: stats maps (`stats`, `dut_stats`), `cpu_map`, `dev_map`, volatile IPv6 addresses, `xdp_process_echo_packet`, `xdp_update_stats`, tester programs, DUT action programs, and BTF tracepoint handlers.
- Dependencies/integration: parses IPv4/IPv6 + UDP + custom TLV payload, uses `bpf_redirect_map`, AF_XDP-related maps, and `tp_btf` hooks.
- Risks/study notes: packet validation is strict and only targets the echo-test protocol; shared stats are plain array counters incremented atomically, so semantics are test-oriented rather than production-grade.
