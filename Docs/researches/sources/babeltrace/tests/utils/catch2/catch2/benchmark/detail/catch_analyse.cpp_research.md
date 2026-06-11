# Research: sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_analyse.cpp

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_analyse.cpp`
Purpose: converts raw `FDuration` samples into `SampleAnalysis`, with or without expensive resampling analysis. Important symbols: `Detail::analyse`, `wrap_estimate`, and the `benchmarkNoAnalysis()` fast path. Dependencies/integration: depends on `analyse_samples()` and `classify_outliers()` from `catch_stats.cpp`, and is called by `Benchmark::run()`. Risk note: the no-analysis path computes a simple mean and assumes at least one sample.
