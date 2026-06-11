# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json/chunk-a02f7b2eba5a-00001-of-00002_research.md` |
| 2 | 262144-317135 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json/chunk-a02f7b2eba5a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a02f7b2eba5a-00001-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json`

This chunk is the beginning of a Cascadelake-X `perf` PMU event table for memory-related x86 events. It is a JSON array of event descriptor objects consumed by perf’s PMU event tooling to expose symbolic event names such as `CYCLE_ACTIVITY.CYCLES_L3_MISS`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, `OCR.*`, and deprecated `OFFCORE_RESPONSE.*` aliases.

Important configuration fields are mostly hardware event encodings: `EventCode`, `UMask`, `Counter`, `CounterMask`, `MSRIndex`, `MSRValue`, `PEBS`, `Data_LA`, `SampleAfterValue`, `Deprecated`, and `Errata`. Basic fixed-pattern events use a single event code and umask, while offcore response/OCR events use `EventCode: "0xB7, 0xBB"` with paired offcore MSRs `0x1a6,0x1a7`. Load-latency events use `EventCode: "0xcd"`, `MSRIndex: "0x3F6"`, and threshold-specific `MSRValue` values such as `0x10`, `0x80`, or `0x200`.

The dominant symbol families visible here are memory-stall/L3-miss counters, HLE retired transaction counters, memory-order machine clears, load-latency sampling events, offcore request/outstanding events, and a large generated-looking matrix of `OCR.*` L3 miss response categories. The `OCR` names combine request type (`ALL_DATA_RD`, `DEMAND_DATA_RD`, `DEMAND_RFO`, prefetch variants, `OTHER`, etc.), location/level (`L3_MISS`, `L3_MISS_LOCAL_DRAM`, `L3_MISS_REMOTE_HOP1_DRAM`), and snoop/result state (`ANY_SNOOP`, `HITM_OTHER_CORE`, `SNOOP_MISS`, `SNOOP_NONE`, etc.).

Dependencies are implicit rather than imported: this file depends on perf’s pmu-events JSON schema/parser, Intel Cascadelake-X PMU encodings, general-purpose counters `0,1,2,3`, PEBS support for selected events, and privileged MSR programming for offcore response and load-latency filters. The deprecated `OFFCORE_RESPONSE.*` entries preserve old event names by pointing users to newer `OCR.*` names while retaining identical encodings.

Integration role: this file is data, not executable code. It lets perf map user-facing event names to raw PMU selectors and auxiliary MSR filters for the Cascadelake-X architecture. It is ABI/tooling-relevant because event names, encodings, deprecation flags, and sample defaults affect scripts, profiling commands, and generated perf event tables.

Risks and caveats: the provided chunk ends mid-object, so the visible text is not a complete valid JSON file by itself. Many descriptions are repetitive or mechanically duplicated, so `EventName`, `MSRValue`, and flags are more authoritative than prose. Offcore entries are easy to break because the meaning depends on synchronized `EventCode`, `MSRIndex`, and `MSRValue` fields. Deprecated aliases must stay encoding-compatible with their replacement `OCR.*` entries. `MACHINE_CLEARS.MEMORY_ORDERING` carries erratum `SKL089`, so consumers should treat its counts cautiously.

Study notes: focus on the repeated field vocabulary first, then learn the event-name taxonomy. For memory analysis, distinguish demand reads/RFOs/code reads from prefetch traffic, and distinguish local DRAM, remote DRAM, remote hit forwarding, and HITM cases. For sampling, note that PEBS/Data_LA load-latency events require both the PMU event and latency-threshold MSR programming.

### Chunk 2: `chunk-a02f7b2eba5a-00002-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json`

This chunk is the tail of a PMU event metadata JSON array for Intel Cascade Lake X memory/transactional events consumed by Linux `perf` tooling. It defines event names, event select codes, unit masks, offcore response MSR encodings, sampling defaults, counter availability, and deprecation metadata.

Important visible event families:

- `OFFCORE_RESPONSE.*`: all visible entries are marked `"Deprecated": "1"` and point users to replacement `OCR.*` event names in `BriefDescription`.
- Prefetch/offcore request categories include `PF_L1D_AND_SW`, `PF_L2_DATA_RD`, `PF_L2_RFO`, `PF_L3_DATA_RD`, and `PF_L3_RFO`.
- Response filters include `L3_MISS`, `L3_MISS_LOCAL_DRAM`, `L3_MISS_REMOTE_DRAM`, and `L3_MISS_REMOTE_HOP1_DRAM`.
- Snoop/result qualifiers include `ANY_SNOOP`, `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `HIT_OTHER_CORE_NO_FWD`, `NO_SNOOP_NEEDED`, `REMOTE_HITM`, `REMOTE_HIT_FORWARD`, `SNOOP_MISS`, `SNOOP_MISS_OR_NO_FWD`, and `SNOOP_NONE`.
- TSX/RTM events include `RTM_RETIRED.*`, `TX_EXEC.MISC*`, and `TX_MEM.*`.

Key configuration fields:

- `EventCode`: hardware event select, e.g. offcore response uses `"0xB7, 0xBB"` while TSX events use `0xC9`, `0x5d`, or `0x54`.
- `UMask`: sub-event mask, usually `0x1` for offcore response encodings, varied for TSX events.
- `MSRIndex`: offcore response filter registers `"0x1a6,0x1a7"`.
- `MSRValue`: exact offcore filter bitmask selecting request/response conditions.
- `Counter`: visible entries target general counters `"0,1,2,3"`.
- `SampleAfterValue`: `100003` for offcore response events and `2000003` for TSX events.
- `PEBS`: visible only on `RTM_RETIRED.ABORTED`, with value `"2"`.

Dependencies and integration role: this is data, not executable code. Its consumers are perf PMU event parsers/generators that expect valid JSON objects with known Intel event-map fields. The offcore entries depend on kernel/perf support for programming `MSR_OFFCORE_RSP0/RSP1` via `MSRIndex` and `MSRValue`. The TSX entries depend on CPU support for RTM/HLE-related PMU events.

Risks:

- This chunk starts mid-object/name, so it is only a partial view; full JSON validity depends on preceding content.
- Deprecated `OFFCORE_RESPONSE.*` aliases may still be used by scripts, but descriptions direct users to `OCR.*`; removing them could break compatibility.
- `MSRValue` constants are dense bitmasks; small transcription errors would silently measure the wrong memory response class.
- Comma-separated `EventCode`/`MSRIndex` values require consumers to handle multiple encodings/registers correctly.
- TSX events may be unavailable or architecturally disabled on some systems despite being listed for this model.

Study notes: treat this file as an ABI-like event catalog. For offcore events, compare entries by request type and response qualifier: the low bits of `MSRValue` distinguish request source/type, while higher bits encode locality/snoop outcome. For transactional events, group by event select: `RTM_RETIRED` counts transaction lifecycle/abort classes, `TX_EXEC` counts abort-prone instruction execution in transactional contexts, and `TX_MEM` counts memory/conflict/capacity/HLE elision-buffer abort causes.
