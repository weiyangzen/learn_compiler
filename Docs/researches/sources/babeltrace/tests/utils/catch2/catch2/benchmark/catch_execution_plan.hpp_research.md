# Research: sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_execution_plan.hpp

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_execution_plan.hpp`
Purpose: stores the chosen sampling plan and executes it. Important symbols: `ExecutionPlan::run()`, `iterations_per_sample`, `estimated_duration`, `warmup_time`, `warmup_iterations`. Dependencies/integration: runs warmup via `run_for_at_least`, measures each sample with `ChronometerModel`, subtracts measured clock cost, and returns per-iteration `FDuration`s for analysis. Risk note: negative post-correction sample times are clamped to zero.
