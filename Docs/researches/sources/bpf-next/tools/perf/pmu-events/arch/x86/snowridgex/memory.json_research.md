# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/memory.json

Source group: `group-004530-27de44c772ca`
Grouped report: `Docs/researches/groups/group-004530-27de44c772ca_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/memory.json`
Purpose: architecture-specific PMU event catalog for Snow Ridge X memory and offcore-response behavior. It mixes ordinary core events such as `MACHINE_CLEARS.*` and `MISALIGN_MEM_REF.*` with a large family of `OCR.*` events that describe memory/code/RFO/prefetch traffic and cache-miss sourcing.

Important symbols/configuration:
- Common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, optional `PEBS`, `Deprecated`, `PublicDescription`, and for offcore events `MSRIndex`/`MSRValue`.
- `MACHINE_CLEARS.MEMORY_ORDERING` uses `EventCode: 0xc3`, `UMask: 0x2`; it is distinct from the disambiguation/page-fault/SMC variants present elsewhere.
- `MISALIGN_MEM_REF.LOAD_PAGE_SPLIT` and `.STORE_PAGE_SPLIT` share `EventCode: 0x13`, differ by `UMask`, and are marked `PEBS: 1`.
- Most of the file is `OCR.*` on `EventCode: 0xB7` with `UMask: 0x1`; the real selector is largely in `MSRValue`, with `MSRIndex: 0x1a6,0x1a7` indicating extra MSR programming.
- Several aliases are retained as deprecated compatibility names, e.g. `OCR.DEMAND_DATA_RD.*` now redirected to `OCR.DEMAND_DATA_AND_L1PF_RD.*`.

Dependencies:
- Depends on the perf PMU-events JSON schema and on consumers that understand offcore-response encoding via `MSRIndex`/`MSRValue`.
- `PEBS: 1` flags dependence on precise sampling support for those specific events.

Integration role:
- Supplies Snow Ridge X memory/offcore event definitions to the `tools/perf/pmu-events` database so user-facing perf event names can resolve to raw event encodings and auxiliary MSR setup.

Risks:
- Many `*_LOCAL` names are byte-for-byte duplicates of non-`LOCAL` variants in this file, so semantic distinction may come from naming convention only, not from unique encoding.
- Deprecated aliases duplicate active encodings; tools or users may count the same hardware behavior under multiple names.
- Offcore events are easy to mis-handle because `EventCode`/`UMask` alone are insufficient; `MSRValue` is essential.
- Hex literals use uppercase `0XB7` in many entries; parsers must tolerate that formatting consistently.

Study notes:
- The `OCR.*` naming pattern groups by request type (`DEMAND_DATA`, `DEMAND_RFO`, `HWPF_L2_*`, `UC_RD`, `UC_WR`, `STREAMING_WR`) and response class (`DRAM`, `L3_MISS`, `LOCAL_DRAM`).
- `SampleAfterValue` is generally `100003` for OCR events, `20003` for machine clears, and `200003` for misalignment events, suggesting hand-tuned default sampling thresholds by event family.
