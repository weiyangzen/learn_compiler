# Research: sources/bpf-next/tools/testing/radix-tree/benchmark.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/radix-tree/benchmark.c`
- Purpose: microbenchmark support for radix-tree insertion, tagging, iteration, and deletion patterns.
- Important symbols: `benchmark_iter()`, `benchmark_insert()`, `benchmark_tagging()`, `benchmark_delete()`, `benchmark_size()`, `benchmark()`.
- Dependencies: radix-tree API, `item_*` helpers from `test.h`, `clock_gettime()`.
- Integration role: supplements correctness tests with timing data across tree sizes and sparsity steps.
- Risks: benchmark results are synthetic and sensitive to host timing noise; `BENCHMARK` conditional loop scaling changes runtime characteristics.
- Study notes: tagged vs untagged iteration timing is the main comparison this file exposes.
