# Research: sources/bpftrace/src/ast/passes/loop_return.h

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/loop_return.h`
- Purpose: declares `CreateLoopReturnPass()`.
- Integration role: factory-only header for the loop-return normalization pass.
- Study note: no local config/state types exposed here; all behavior lives in the `.cpp`.
