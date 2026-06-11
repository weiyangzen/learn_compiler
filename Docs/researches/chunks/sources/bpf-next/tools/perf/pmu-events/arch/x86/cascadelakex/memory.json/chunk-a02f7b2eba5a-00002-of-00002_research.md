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
