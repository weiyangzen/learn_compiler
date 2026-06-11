# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/for_each.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/for_each.c`
Purpose: validates `bpf_for_each_map_elem`-style behavior over hash, array, percpu, multi-map, and mutation cases. Important symbols are the per-subtest skeletons, `pkt_v4`-driven `bpf_prog_test_run_opts()`, and BSS fields like `hashmap_output`, `percpu_*`, and `data_output`. Dependencies: multiple generated skeletons and libbpf map update/lookup helpers. Risks/study notes: several tests depend on precise side effects in BPF callbacks (e.g. deleting a hash element, selecting array vs hash by `use_array`), so reading the paired BPF programs is necessary to understand the expected totals.
