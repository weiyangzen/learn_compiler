# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_bpf2bpf.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_bpf2bpf.c`
- Purpose: verifies XDP program introspection using fentry/fexit and `bpf_xdp_output()` perf samples across different packet sizes, including multi-buffer payloads.
- Important symbols/config: `on_sample()` validates metadata (`ifindex`, `pkt_len`) and payload bytes; `run_xdp_bpf2bpf_pkt_size()` test-runs the target XDP program with chosen packet lengths and checks perf output plus fentry/fexit BSS results.
- Dependencies/integration: loads `test_xdp.skel` for the target XDP program and `test_xdp_bpf2bpf.skel` for tracing, using `bpf_program__set_attach_target()` instead of `attach_prog_fd`.
- Risks/study notes: packet-size coverage spans 54B-equivalent, 1K, 4100, and 8200, so it intentionally hits multi-buffer cases; correctness depends on loopback ifindex and stable perf event ordering.
