# Research: sources/bpf-next/tools/perf/tests/mem2node.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/mem2node.c`
- Purpose: tests address-to-memory-node mapping derived from perf environment memory-node metadata.
- Key symbols: `get_bitmap()` parses CPU/node ranges with `perf_cpu_map__new`; `test__mem2node()` synthesizes three `memory_node` entries with bitmap sets and fixed `memory_bsize`, then checks `mem2node__node()` for hits and misses across address ranges.
- Dependencies/integration: exercises `mem2node__init`, `mem2node__node`, and `mem2node__exit` against `struct perf_env`.
- Risks/study notes: the test assumes a simple linear block size model (`memory_bsize = 0x100`); it is a pure logical mapping test, not NUMA discovery.
