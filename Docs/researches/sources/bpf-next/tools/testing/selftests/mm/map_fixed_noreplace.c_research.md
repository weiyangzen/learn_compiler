# Research: sources/bpf-next/tools/testing/selftests/mm/map_fixed_noreplace.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/map_fixed_noreplace.c`
- Purpose/integration: small regression test for `MAP_FIXED_NOREPLACE`, asserting expected failure on overlap and success on exact free adjacency.
- Key points: `find_base_addr()` reserves then unmaps a free span, and `main()` walks explicit overlap/containment/adjacency cases while reporting through kselftest; dependencies are basic `mmap`/`munmap` plus `/proc/$pid/maps` debug dumping; risks/study notes: the probe-and-reuse pattern assumes the chosen hole stays free until later mappings.
