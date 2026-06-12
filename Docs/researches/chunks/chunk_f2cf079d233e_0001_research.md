# Chunk Research: chunk_f2cf079d233e_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json`  
Line range: 1-6434

## Scope

This chunk is the first 6,434 lines of a 7,766-line JSON PMU event table for the Linux perf `pmu-events` database, specifically the `arch/x86/cascadelakex` memory event set. It starts at the opening JSON array and contains complete event objects through `OFFCORE_RESPONSE.PF_L1D_AND_SW.L3_MISS_REMOTE_HOP1_DRAM.HITM_OTHER_CORE`, then stops at line 6434 inside the next event object's `BriefDescription`. The file-level JSON document is therefore not syntactically complete within this chunk.

The visible data is a list of event descriptor objects consumed by perf's PMU event tooling rather than executable code. The effective API is the schema and naming contract expected by the perf JSON parsers.

## Visible APIs and Data Contract

Each event object describes one named hardware performance event. Common schema keys visible in this chunk are:

- `EventName`: public perf event name, using dotted taxonomy such as `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_64`, `OCR.ALL_DATA_RD.L3_MISS.ANY_SNOOP`, or deprecated `OFFCORE_RESPONSE.*` aliases.
- `EventCode` and `UMask`: raw hardware event select and unit-mask values. Most offcore events use `EventCode: "0xB7, 0xBB"` and `UMask: "0x1"`.
- `Counter`: allowed programmable counters, generally `"0,1,2,3"`.
- `SampleAfterValue`: default sample period value, often `100003` for offcore events, with larger or smaller values for high-level latency and transaction events.
- `BriefDescription` and sometimes `PublicDescription`: human-readable perf descriptions.
- `MSRIndex` and `MSRValue`: extra model-specific register programming for events requiring MSR configuration. Offcore events use `MSRIndex: "0x1a6,0x1a7"`; load-latency events use `MSRIndex: "0x3F6"`.
- `PEBS`: visible on HLE and load-latency events, marking precise event support.
- `Data_LA`: visible on `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, indicating data linear-address sampling support.
- `CounterMask`: visible on `CYCLE_ACTIVITY.*` and `OFFCORE_REQUESTS_OUTSTANDING.*`.
- `Errata`: visible on `MACHINE_CLEARS.MEMORY_ORDERING` as `SKL089`.
- `Deprecated`: visible on legacy `OFFCORE_RESPONSE.*` entries, pointing users toward `OCR.*` replacements.

Visible event-family counts by `EventName` prefix are: 2 `CYCLE_ACTIVITY`, 8 `HLE_RETIRED`, 1 `MACHINE_CLEARS`, 8 `MEM_TRANS_RETIRED`, 350 `OCR`, 1 `OFFCORE_REQUESTS`, 3 `OFFCORE_REQUESTS_OUTSTANDING`, and 245 visible `OFFCORE_RESPONSE` names. The final chunk boundary also includes a partial `OFFCORE_RESPONSE.PF_L1D_AND_SW...HIT_OTHER_CORE_FWD` object whose `EventName` is beyond line 6434 and must be resolved by the next chunk.

## Event Families

The chunk opens with core memory-stall and transactional-memory events:

- `CYCLE_ACTIVITY.CYCLES_L3_MISS` and `CYCLE_ACTIVITY.STALLS_L3_MISS` use `EventCode: 0xA3`, different `CounterMask` values, and describe cycles or execution stalls while demand-load L3 misses are outstanding.
- `HLE_RETIRED.*` events use `EventCode: 0xC8` with different `UMask` values for HLE start, commit, and abort categories. `HLE_RETIRED.ABORTED` is marked PEBS-capable.
- `MACHINE_CLEARS.MEMORY_ORDERING` uses `EventCode: 0xC3`, carries erratum `SKL089`, and counts memory-ordering machine clears.
- `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` contains thresholds 4, 8, 16, 32, 64, 128, 256, and 512 cycles. These all use `EventCode: 0xcd`, `UMask: 0x1`, `PEBS: 2`, `Data_LA: 1`, and `MSRIndex: 0x3F6`, with `MSRValue` encoding the latency threshold.

Most of the chunk is generated-looking offcore response coverage. The modern `OCR.*` entries appear first. They combine request classes with L3-miss locality/snoop-result categories:

- Request classes visible in complete 25-entry blocks include `ALL_DATA_RD`, `ALL_PF_DATA_RD`, `ALL_PF_RFO`, `ALL_READS`, `ALL_RFO`, `DEMAND_CODE_RD`, `DEMAND_DATA_RD`, `DEMAND_RFO`, `OTHER`, `PF_L1D_AND_SW`, `PF_L2_DATA_RD`, `PF_L2_RFO`, `PF_L3_DATA_RD`, and `PF_L3_RFO`.
- Each complete request class expands across L3-miss response categories such as `ANY_SNOOP`, `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `HIT_OTHER_CORE_NO_FWD`, `NO_SNOOP_NEEDED`, `REMOTE_HITM`, `REMOTE_HIT_FORWARD`, `SNOOP_MISS`, `SNOOP_NONE`, local-DRAM variants, remote-DRAM `SNOOP_MISS_OR_NO_FWD`, and remote-hop1 DRAM variants.
- These entries program offcore response select registers through `MSRIndex: 0x1a6,0x1a7` and differ mainly by `MSRValue`.

After the `OCR.*` block, there are direct `OFFCORE_REQUESTS*` entries for demand-data read L3 misses and outstanding request cycles/counts. These use `EventCode: 0x60` or `0xB0` rather than the `0xB7, 0xBB` offcore-response pair.

The later visible section is a deprecated alias layer under `OFFCORE_RESPONSE.*`. These objects retain the same low-level `EventCode`, `MSRIndex`, `MSRValue`, `UMask`, counter list, and sample period shape as their corresponding `OCR.*` events, but carry `Deprecated: "1"` and descriptions of the form "Refer to new event OCR...". The deprecated block is visible from `OFFCORE_RESPONSE.ALL_DATA_RD...` through part of `OFFCORE_RESPONSE.PF_L1D_AND_SW...`; later deprecated request classes continue beyond the chunk.

## Control Flow and Consumer Behavior

There is no local code control flow. Runtime behavior comes from perf tooling that reads the JSON array, validates object keys, and exposes each `EventName` as a selectable event for the Cascadelake-X CPU model.

Expected consumer flow inferred from this data:

1. Load the full `memory.json` as one JSON array. This chunk alone cannot be parsed because it lacks the array tail and stops mid-object.
2. Iterate each object and register `EventName` as a perf event alias for the architecture.
3. Convert string-valued hardware encodings into PMU programming values: `EventCode`, `UMask`, optional `CounterMask`, optional `MSRIndex`/`MSRValue`, and optional PEBS/Data_LA metadata.
4. Preserve `Deprecated` metadata so user-facing tooling can warn or hide old `OFFCORE_RESPONSE.*` aliases while still accepting them.
5. Use `BriefDescription`/`PublicDescription` for perf list/help output.

The important control dependency is the full-file JSON structure: this chunk opens the array but cannot close it. Any parser, schema validator, or merge step must include the following chunks before attempting normal JSON parsing.

## State and Invariants

The file stores declarative hardware-event state. No mutable program state is modified here, but the entries encode PMU programming state used by perf:

- Counter availability is consistently limited to programmable counters `0,1,2,3` for visible events.
- Offcore-response events target MSRs `0x1a6,0x1a7`, so duplicate `EventCode: "0xB7, 0xBB"` events are distinguished by `MSRValue`.
- Load-latency sampling uses MSR `0x3F6`; changing these `MSRValue` thresholds would alter semantic meaning of `LOAD_LATENCY_GT_*`.
- Deprecated `OFFCORE_RESPONSE.*` aliases preserve backward compatibility with older event names while referring to `OCR.*`.
- Event-name taxonomy is part of the external interface; spelling, dots, and suffix ordering are significant for user commands and any generated indices.

## Dependencies

Visible dependencies are data-level rather than import-level:

- Linux perf's PMU events parser must understand this JSON schema and the special fields used here.
- The Cascadelake-X PMU hardware model must support these event codes, unit masks, PEBS capabilities, offcore response MSRs, and load-latency MSR settings.
- Deprecated entries depend on corresponding `OCR.*` replacement names being present in this file or adjacent chunks.
- The broader `pmu-events` build process likely combines this file with the architecture's other JSON event files and maps it to the correct CPU model.

## Risks

- The chunk boundary cuts an event object at line 6434. Any chunk-only validation with a JSON parser will fail unless it is boundary-aware.
- The file has many mechanically repeated offcore entries where a single typo in `MSRValue`, request-class suffix, or replacement name can create a valid-looking but wrong event.
- `OFFCORE_RESPONSE.*` aliases are deprecated but still present; consumers that drop deprecated entries could break backward compatibility for existing user scripts.
- Several `BriefDescription` strings in the `OCR.*` block are sparse or repeat the event name rather than describing behavior. User-facing help quality depends on later curation or upstream correctness.
- `EventCode: "0xB7, 0xBB"` and `MSRIndex: "0x1a6,0x1a7"` contain comma-separated alternatives in one string. Parsers must treat them as paired programming options, not a single scalar.
- Erratum `SKL089` on `MACHINE_CLEARS.MEMORY_ORDERING` indicates silicon-specific caveats that downstream documentation or tests should preserve.

## Unresolved Cross-Chunk References

- Lines 6433-6434 begin a deprecated `OFFCORE_RESPONSE.PF_L1D_AND_SW.L3_MISS_REMOTE_HOP1_DRAM.HIT_OTHER_CORE_FWD` object; its remaining fields continue after this chunk.
- The deprecated `OFFCORE_RESPONSE.PF_L1D_AND_SW` block is incomplete in this range, and later `OFFCORE_RESPONSE.PF_L2_*` and `PF_L3_*` deprecated aliases are visible only in later lines.
- The closing JSON array and any trailing complete event objects are outside this chunk, so whole-file validity and total event counts require the remaining chunks.
- Replacement target consistency for all deprecated entries can only be fully verified after later chunks confirm all referenced `OCR.*` names and any remaining aliases.
