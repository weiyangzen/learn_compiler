# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bloom_filter_map.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bloom_filter_map.c`
- Purpose: end-to-end validation of `BPF_MAP_TYPE_BLOOM_FILTER`, including creation constraints, update/lookup semantics, and map-in-map use.
- Important symbols: `test_fail_cases()`, `test_success_cases()`, `setup_progs()`, `check_bloom()`, `test_inner_map()`.
- Dependencies/config: uses raw map syscalls (`bpf_map_create`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_map_delete_elem`) and `bloom_filter_map.skel.h`; `SYS_getpgid` is used as a trigger for attached programs.
- Integration role: covers both UAPI validation and BPF program interaction with bloom filter maps, including inner-map placement inside an outer map and cleanup via deletion from the outer map.
- Risks/study notes: bloom filters have probabilistic semantics, but this test uses controlled inserted values and BPF-side checks to avoid false-positive ambiguity. It also codifies unsupported flags like `BPF_F_NO_PREALLOC`.
