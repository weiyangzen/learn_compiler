# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_helpers.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_helpers.c`
Purpose: cpumap redirect and cpumap program behavior test. Important symbols: `cpu_map`, `xdp_redir_prog()` using `bpf_redirect_map()`, `xdp_dummy_cm()` checking `bpf_get_smp_processor_id()` and `ctx->ingress_ifindex`, and `redirect_count` as observable state. Dependencies/integration: exercises ordinary XDP, cpumap programs, and `xdp.frags/cpumap` attach sections. Risks/study: `redirect_count++` is non-atomic and only meaningful in controlled test conditions; `IFINDEX_LO` is hard-coded test configuration.
