# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/hashmap.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/hashmap.c`
Purpose: unit tests libbpf’s userspace `hashmap` implementation, including set/add/update/delete, iteration, multimap append, pointer-key interface, and empty-map behavior. Important symbols are custom hash/equality functions, `exp_cap()`, `ELEM_CNT`, and iterator macros like `hashmap__for_each_entry_safe`. Dependencies: `bpf/hashmap.h` only; no kernel interaction. Risks/study notes: this file documents expected API semantics well, including growth heuristic and multimap collision handling.
