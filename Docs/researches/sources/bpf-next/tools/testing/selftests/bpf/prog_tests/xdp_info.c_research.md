# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_info.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_info.c`
- Purpose: queries XDP attachment IDs and feature flags on loopback before and after attaching a dummy XDP program.
- Important symbols/config: checks `bpf_xdp_query_id()` for none/SKB/DRV modes, loads `xdp_dummy.bpf.o`, attaches in SKB mode, rechecks returned program IDs, and asserts `bpf_xdp_query()` reports zero driver-mode features on loopback.
- Dependencies/integration: uses plain object loading and XDP query APIs only.
- Risks/study notes: mostly ABI smoke coverage; assumes loopback is ifindex 1 and that driver-mode queries on `lo` succeed but return no features.
