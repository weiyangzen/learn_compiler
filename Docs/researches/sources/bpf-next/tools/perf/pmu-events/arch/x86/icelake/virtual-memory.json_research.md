# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/virtual-memory.json

Source group: `group-004494-d11a769155bf`
Grouped report: `Docs/researches/groups/group-004494-d11a769155bf_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/virtual-memory.json`
Purpose: declarative PMU event table for Ice Lake virtual-memory/TLB behavior used by `perf` PMU event lookup. It maps event names to raw encodings and short/public descriptions.

Important symbols/configuration:
- Event families are grouped by `EventCode`: `0x08` for `DTLB_LOAD_MISSES.*`, `0x49` for `DTLB_STORE_MISSES.*`, `0x85` for `ITLB_MISSES.*`, `0xBD` for `TLB_FLUSH.*`.
- Encodings are defined with `UMask`; some variants also use `CounterMask: "1"` for cycle-qualified “*_WALK_ACTIVE” forms.
- All visible entries target generic core counters `0,1,2,3`.
- `SampleAfterValue` is consistently present and likely feeds default sampling periods for perf-generated aliases.

Dependencies:
- Consumed by the perf PMU-events JSON parser/generator; schema dependencies visible here are field names such as `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`.
- Architecture dependency is explicit in the path: Ice Lake x86 core PMU semantics.

Integration role:
- Supplies high-level aliases for TLB miss, page-walk, and flush observability so users do not need raw event encodings.
- Separates load/store/instruction translation behavior and page-size-specific completed walks (`1G`, `2M_4M`, `4K`).

Risks:
- `WALK_ACTIVE` and `WALK_PENDING` share the same `EventCode`/`UMask` within each family, differentiated only by `CounterMask` presence on `WALK_ACTIVE`; tooling must preserve that distinction.
- Coverage is intentionally partial: e.g. only visible flush aliases are `DTLB_THREAD` and `STLB_ANY`.
- Semantics are CPU-model-specific; copying these encodings to other x86 models would be unsafe.

Study notes:
- Read this as a raw-to-friendly translation layer, not executable logic.
- Useful patterns: page-walk completion can be decomposed by page size, while “active/pending” expose latency pressure rather than event counts.
- For perf analysis, `STLB_HIT` vs `WALK_COMPLETED` separates second-level TLB rescue from full page-table walk cost.
