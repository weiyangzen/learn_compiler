# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-memory.json

Source group: `group-004492-c1d94bd4eda4`
Grouped report: `Docs/researches/groups/group-004492-c1d94bd4eda4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-memory.json`
- Purpose: HaswellX integrated memory controller (`iMC`) PMU catalog covering DRAM command traffic, queueing, power states, throttling, and fine-grained rank/bank access patterns.
- Important symbols/config: schema fields are the same core PMU-event fields plus `ScaleUnit="64Bytes"` on derived bandwidth-like aliases such as `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE`. Major families are `UNC_M_ACT_COUNT`, `UNC_M_CAS_COUNT`, `UNC_M_PRE_COUNT`, `UNC_M_MAJOR_MODES`, power/CKE/throttle events, `RPQ/WPQ` queue events, and very large `RD_CAS_*` / `WR_CAS_*` rank-bank maps.
- Dependencies/integration: relies on perf’s JSON event schema and HaswellX `iMC` uncore PMU support; these definitions are package-scoped (`PerPkg=1`) and channel-local via the `iMC` unit.
- Risks: the file is repetitive and therefore error-prone. Many `PublicDescription` strings for rank-specific events still say “Rank 0” even when `EventName` is `RANK1`, `RANK4`, etc., so textual docs are not always trustworthy. Some events omit `EventCode` or `UMask` where other nearby entries have them (`UNC_M_CLOCKTICKS`, `UNC_M_DCLOCKTICKS`, some bank0 entries), which may reflect schema conventions or incomplete data. Counter pressure is significant because most events are restricted to `0-3`.
- Study notes: break the file into layers: command issuance (`ACT/CAS/PRE`), controller mode/power behavior, queue health (`RPQ/WPQ`), then bank/rank localization. The `RD_CAS_*` and `WR_CAS_*` blocks are essentially enumerations over rank and bank selectors encoded through `EventCode` plus `UMask`.
