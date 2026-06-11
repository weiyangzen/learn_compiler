# Research: sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.hpp

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.hpp`
Purpose: internal C++ types backing the public validator API.

Important symbols/configuration: `ClockCorrelationError` stores error type plus optional actual/reference clock classes and stream class; `ClockCorrelationValidator` maintains `PropsExpectation` state and a strong shared reference `_mRefClockClass` so pointer identity remains meaningful across validation.

Dependencies/integration/risk/study notes: depends on `bt2` wrapper types and the public C enum values; core design point is stateful validation over a sequence, not stateless per-message checking.
