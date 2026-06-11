# Research: sources/babeltrace/src/plugins/ctf/common/src/clk-cls-cfg.hpp

Source group: `group-000027-c0a9d2f3efe3`
Grouped report: `Docs/researches/groups/group-000027-c0a9d2f3efe3_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/clk-cls-cfg.hpp`
- Purpose: holds source-side clock-class override/configuration knobs.
- Important symbols: `ctf::src::ClkClsCfg` with `offsetSec`, `offsetNanoSec`, and `forceOriginIsUnixEpoch`.
- Dependencies: only `<cstdint>`.
- Integration role: likely passed into source-side metadata or clock setup code to adjust origin/offset without mutating the IR type definitions themselves.
- Risks/study notes: semantics are intentionally narrow and transport-level; there is no validation here for nanosecond range or consistency between offset fields.
