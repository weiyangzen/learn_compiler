# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/virtual-memory.json

Source group: `group-004506-79f88b557c56`
Grouped report: `Docs/researches/groups/group-004506-79f88b557c56_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/virtual-memory.json`
- Purpose: core PMU event definitions for virtual-memory/page-walk behavior on Knights Landing.
- Important symbols/config: `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` is a precise (`PEBS: "1"`) retired-load DTLB miss event with `Data_LA: "1"`. The `PAGE_WALKS.*` family splits total cycles vs completed walks, and D-side vs I-side. `EdgeDetect: "1"` marks walk-count events (`*_WALKS`) while non-edge variants count in-progress cycles.
- Dependencies: same JSON schema, but this file uses extra perf metadata fields beyond raw encoding: `PEBS`, `Data_LA`, `EdgeDetect`, `PublicDescription`, and `SampleAfterValue`. Consumers must preserve those because they affect sampling behavior and event semantics.
- Integration role: this is a narrow core-side supplement to the larger memory/cache tables, focused specifically on translation overhead and page-walk latency/throughput.
- Risks: the distinction between walk counts and walk cycles is easy to blur because they share `EventCode: 0x05` and differ mainly by `EdgeDetect` and `UMask`. `PAGE_WALKS.D_SIDE_WALKS` description says “completed or started,” while the I-side says “completed,” so the prose itself is not perfectly uniform.
- Study notes: the file is small but semantically dense. The useful pairing is `PAGE_WALKS.*_CYCLES` with `PAGE_WALKS.*_WALKS` to estimate average walk cost, and `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` to tie translation misses back to retired memory ops.
