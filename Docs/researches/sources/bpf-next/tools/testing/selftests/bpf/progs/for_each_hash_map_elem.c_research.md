# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_hash_map_elem.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_hash_map_elem.c`
Purpose: positive iteration tests for hash and percpu-hash maps, including nested iteration from a callback. Key symbols are maps `hashmap`/`percpu_map`, `struct callback_ctx`, callbacks `check_hash_elem()` and `check_percpu_elem()`, and outputs like `hashmap_output`, `hashmap_elems`, `percpu_output`; study notes should focus on deletion during iteration and nested callback invocation patterns.
