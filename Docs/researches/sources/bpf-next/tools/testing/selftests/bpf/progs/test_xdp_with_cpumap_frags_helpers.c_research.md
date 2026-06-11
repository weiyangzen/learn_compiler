# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_frags_helpers.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_cpumap_frags_helpers.c`
Purpose: minimal cpumap helper program set, including fragment-aware attach sections. Important symbols: `cpu_map` (`BPF_MAP_TYPE_CPUMAP`), `xdp_dummy_cm` in `SEC("xdp/cpumap")`, and `xdp_dummy_cm_frags` in `SEC("xdp.frags/cpumap")`. Integration role: verifies loader/verifier handling of cpumap programs with and without frags support. Risks/study: no functional logic; the real test point is section naming and attach-type compatibility.
