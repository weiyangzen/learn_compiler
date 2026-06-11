# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_progmap.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_progmap.c`
Purpose: freplace/XDP progmap fixture with a cpumap and an XDP program. Important symbols are `cpu_map`, `xdp_drop_prog()` on `xdp/cpumap`, and `xdp_cpumap_prog()` returning `bpf_redirect_map()`; integration is replacement/progmap behavior testing.
