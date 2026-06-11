# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/normalize-clk-offset.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/normalize-clk-offset.cpp`
Purpose: canonicalizes clock offsets so `offsetCycles < freq`, carrying whole seconds into `offsetSeconds`.

Important symbols/configuration:
- `normalizeClkOffset(long long, unsigned long long, unsigned long long) -> std::pair<...>`.

Dependencies/integration:
- Used during metadata finalization after applying configured clock offsets.

Risks/study notes:
- No guard for `freq == 0`; callers must guarantee a valid clock frequency.
- Only handles overflow from cycles to seconds, not negative-cycle representations.
