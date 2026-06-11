# Research: sources/binutils-gdb/gprofng/src/Sample.cc

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/Sample.cc`
- Purpose: implements per-sample timing/usage normalization.
- Important symbols:
  - Constructor initializes timing labels and validation state.
  - `get_usage` lazily validates `PrUsage`.
  - `validate_usage` clamps negative time buckets to zero and ensures summed state time is at least `pr_rtime` by inflating sleep time.
- Dependencies: `Sample.h`, `util.h`, `Exp_Layout.h`, `PrUsage`.
- Integration role: a small data-quality guard for experiment overview/statistics code that consumes `PrUsage`.
- Risks:
  - Adjustment policy is lossy: any deficit versus `pr_rtime` is silently pushed into sleep time.
  - `validated` is toggled both in `get_usage` and `validate_usage`; harmless but easy to misread.
- Study notes:
  - `Experiment` is a friend and is responsible for populating raw sample fields.
