# Research: sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_benchmark_function.hpp

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_benchmark_function.hpp`
Purpose: fixed-overhead callable erasure for benchmarks, replacing `std::function`. Important symbols: `BenchmarkFunction`, nested `callable`/`model<Fun>`, and `is_related_v`. Dependencies/integration: bridges arbitrary user lambdas into `Chronometer`-based execution while avoiding small-buffer-optimization variability. Risk note: heap allocation is always used, trading performance for predictability.
