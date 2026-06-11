# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_devmap_helpers.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_devmap_helpers.c`
Purpose: devmap redirect helper coverage plus valid/invalid devmap program section handling. Important symbols: `dm_ports`, `xdp_redir_prog()` using `bpf_redirect_map()`, intentionally invalid `xdp_dummy_prog` under plain `SEC("xdp")`, and valid `xdp_dummy_dm` under `SEC("xdp/devmap")` that logs ingress/egress ifindex and packet length. Dependencies/integration: uses `bpf_trace_printk()` and devmap-specific section names to test loader/verifier rules. Risks/study: `bpf_trace_printk()` is only for observability; correctness hinge is expected attach type encoded in SEC string.
