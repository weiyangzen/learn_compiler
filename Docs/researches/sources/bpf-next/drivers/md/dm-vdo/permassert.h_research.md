# Research: sources/bpf-next/drivers/md/dm-vdo/permassert.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/permassert.h`
- Purpose: lightweight assertion framework with must-use semantics.
- Important symbols/config:
  - `vdo_must_use()` hack preserves `__must_check` on assertion expressions.
  - `VDO_ASSERT(expr, ...)` returns status and should be checked.
  - `VDO_ASSERT_LOG_ONLY(expr, ...)` logs on failure without enforcing use.
- Dependencies/integration:
  - Used throughout the subset for debug/invariant checks without crashing.
- Risks:
  - Since assertions return error codes instead of stopping execution, unchecked results can hide invariant violations.
- Study notes:
  - `likely(expr)` keeps fast path cheap.
