# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/other.json

Source group: `group-004475-c8583343de85`
Grouped report: `Docs/researches/groups/group-004475-c8583343de85_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/other.json`
Purpose: PMU event manifest for miscellaneous CascadelakeX events not grouped into the pipeline file, with strong emphasis on offcore-response (`OCR.*`) filters plus a few power and interrupt counters.

Important symbols/configuration: each array entry is an event record with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and sometimes `MSRIndex`/`MSRValue`. The non-OCR entries include `CORE_POWER.LVL0_TURBO_LICENSE`, `...LVL1...`, `...LVL2...`, `CORE_POWER.THROTTLE`, and `HW_INTERRUPTS.RECEIVED`. Most of the file is a large `OCR.*` matrix sharing `EventCode: "0xB7, 0xBB"` and `MSRIndex: "0x1a6,0x1a7"`, with `MSRValue` selecting request type and response/snoop supplier. Families include `ALL_DATA_RD`, `ALL_PF_DATA_RD`, `ALL_PF_RFO`, `ALL_READS`, `ALL_RFO`, `OTHER`, `PF_L1D_AND_SW`, `PF_L2_DATA_RD`, `PF_L2_RFO`, `PF_L3_DATA_RD`, `PF_L3_RFO`. Response refinements include `ANY_RESPONSE`, `PMM_HIT_LOCAL_PMM.*`, and `SUPPLIER_NONE.*` variants like `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `NO_SNOOP_NEEDED`, `SNOOP_MISS`, `SNOOP_NONE`.

Dependencies/integration role: this is ABI-relevant perf event encoding data. Consumers must program generic PMU fields plus offcore-response MSRs exactly as declared. The paired `EventCode` and `MSRIndex` values imply integration with perf’s offcore-response event machinery for x86 server parts. PMM-specific names indicate support for persistent-memory visibility in higher-level analysis.

Risks: offcore events are fragile because correctness depends on the exact `MSRValue` bitmask; any bad constant produces valid-looking but wrong counts. The schema uses comma-separated strings for multi-register fields (`EventCode`, `MSRIndex`) rather than structured arrays, so parser behavior matters. There is visible description duplication/noise in many `BriefDescription` strings, which is harmless for counting but weakens documentation quality. All entries use `Counter: "0,1,2,3"`, so no visible guardrails prevent invalid use on unsupported counters or CPUs outside this specific arch directory.

Study notes: learn the pattern instead of memorizing each row. The request class is encoded in the `EventName` stem, while the response/snoop outcome is encoded in the suffix and materialized by `MSRValue`. The PMM-local variants are especially notable because they distinguish media-local hits from generic supplier/snoop outcomes.
