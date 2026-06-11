# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_lookup.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_lookup.c`
- Purpose/role: configurable hashmap lookup benchmark with tunable key size, map flags, max entries, populated entries, and loop count.
- Key symbols/deps/risks: `bench_hashmap_lookup_argp` parses runtime knobs; `setup()` sizes `hash_map_bench`, seeds deterministic/randomized keys in BSS, populates the map, and attaches the benchmark program; `hashmap_report_final()` derives mean/stddev from per-CPU timing samples. Study note: key material uses `patch_key()` to make the first word deterministic while leaving the remainder randomized.
