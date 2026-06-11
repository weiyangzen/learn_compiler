# Research: sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_stats.cpp

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_stats.cpp`
Purpose: numeric/statistical core for benchmark analysis. Important symbols: `weighted_average_quantile`, `classify_outliers`, `mean`, `bootstrap`, `analyse_samples`, plus helper algorithms for resampling, jackknife, inverse error function, and normal quantiles. Dependencies/integration: fed by `catch_analyse.cpp` to compute confidence intervals and outlier variance, optionally using `std::async` when `CATCH_CONFIG_USE_ASYNC` is enabled. Risk note: several algorithms mutate or partially reorder sample buffers in place, so callers must treat ranges as scratch space.
