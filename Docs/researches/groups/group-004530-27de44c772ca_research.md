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

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/other.json`
Purpose: miscellaneous Snow Ridge X PMU definitions that do not fit pure memory or pipeline buckets, including bus-lock accounting, interrupt visibility, deprecated stall aliases, and additional offcore-response “any response” / “outstanding” events.

Important symbols/configuration:
- `BUS_LOCK.*` all use `EventCode: 0x63`; `BUS_LOCK.SELF_LOCKS` is edge-detected and replaces deprecated `BUS_LOCK.ALL`.
- `BUS_LOCK.BLOCK_CYCLES` and `BUS_LOCK.LOCK_CYCLES` count blocked cycles with `UMask: 0x2` and `0x1` respectively; deprecated `CYCLES_*` names mirror them.
- `HW_INTERRUPTS.*` uses `EventCode: 0xcb` with separate modes for received interrupts, masked cycles, and pending-while-masked cycles.
- `C0_STALLS.LOAD_*` entries are explicitly deprecated and point at `MEM_BOUND_STALLS.*` events not shown in this subset.
- `OCR.*` entries again use `EventCode: 0xB7`, `UMask: 0x1`, and `MSRIndex`/`MSRValue`; `OUTSTANDING` variants use only `MSRIndex: 0x1a6` and encode latency-style counting in the high bit of `MSRValue`.

Dependencies:
- Depends on the same perf JSON event loader and on support for offcore MSR programming.
- Cross-file dependency is visible in the deprecation messages: this file assumes consumers can map users from old names to replacement names defined elsewhere.

Integration role:
- Extends the Snow Ridge X event namespace with lock/interruption observability and generic offcore-response views that complement the more specialized selectors in `memory.json`.

Risks:
- Deprecated aliases reference replacement events that are not present in this file, so partial ingestion without the full Snow Ridge X directory would leave dangling guidance.
- `OUTSTANDING` events appear to change interpretation from “count transactions” to “accumulate cycles until response”; consumers must not treat them like plain event counters.
- Bus-lock events distinguish self-issued locks from cycles blocked by others; misreading the naming can invert ownership attribution.

Study notes:
- This file is the clearest place to see two OCR modes: “`ANY_RESPONSE`” for broad transaction counting and “`OUTSTANDING`” for latency exposure.
- The `HW_INTERRUPTS.PENDING_AND_MASKED` description is unusually detailed and documents exact architectural gating conditions; it is more behaviorally constrained than the shorter descriptions around it.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/pipeline.json`
Purpose: Snow Ridge X PMU definitions for control-flow retirement, speculation recovery, front-end/back-end topdown slots, clocks, retired instructions/uops, load blocking, and machine clears.

Important symbols/configuration:
- Branch retirement and misprediction families use `EventCode: 0xc4` and `0xc5`, with fine-grained `UMask` selectors such as `JCC`, `TAKEN_JCC`, `RETURN`, `IND_CALL`, and `NON_RETURN_IND`; many are `PEBS: 1`.
- Clock and retired-instruction events include both fixed-counter names (`CPU_CLK_UNHALTED.CORE`, `.REF_TSC`, `INST_RETIRED.ANY`) and programmable-counter aliases (`*_P` forms).
- `LD_BLOCKS.*` on `EventCode: 0x03` separates `4K_ALIAS`, `DATA_UNKNOWN`, `STORE_FORWARD`, and aggregate `ALL`; all are `PEBS: 1`.
- `MACHINE_CLEARS.*` on `EventCode: 0xc3` covers aggregate, disambiguation, page-fault, and self-modifying-code causes.
- Topdown slot-accounting is encoded via `TOPDOWN_BAD_SPECULATION` (`0x73`), `TOPDOWN_BE_BOUND` (`0x74`), `TOPDOWN_FE_BOUND` (`0x71`), and `TOPDOWN_RETIRING.ALL` (`0xc2`).
- Uop/instruction retirement uses `INST_RETIRED.ANY(_P)`, `UOPS_ISSUED.ANY`, and `UOPS_RETIRED.*`; some `UOPS_RETIRED` subevents share `EventCode: 0xc2` with `TOPDOWN_RETIRING.ALL`, differentiated by `UMask`.

Dependencies:
- Depends on perf’s event-description loader understanding fixed-counter versus programmable-counter entries.
- Precise events depend on `PEBS` support.
- The topdown family depends on consumer logic knowing these are slot metrics rather than literal instruction or cycle counts.

Integration role:
- Provides the core execution-pipeline and topdown-analysis vocabulary for Snow Ridge X in `tools/perf`, enabling both low-level raw event use and higher-level performance diagnosis.

Risks:
- Same hardware event code may back very different semantics; for example `0xc2` is used for retiring slots and several uop-retirement subevents, so tooling must respect `EventName`/`UMask` pairings exactly.
- Deprecated entries like `CYCLES_DIV_BUSY.ANY`, `TOPDOWN_BAD_SPECULATION.MONUKE`, and `TOPDOWN_BE_BOUND.STORE_BUFFER` remain present and can confuse metric selection.
- Fixed-counter and programmable aliases expose the same conceptual metric through different hardware paths; double-counting is possible if both are used together without care.
- Topdown events count “issue slots” or “retirement slots,” not instructions, so naive ratio calculations against ordinary counters may be wrong.

Study notes:
- This file encodes a practical hierarchy for execution diagnosis: clocks/instructions for baseline, branch retire/mispredict for control flow, `LD_BLOCKS` and `MACHINE_CLEARS` for replay-like disruptions, then topdown events for slot attribution.
- `PublicDescription` text is most informative for `TOPDOWN_*` entries; it clarifies which recovery windows or frontend/backend causes are included, which matters more than the short `BriefDescription`.
