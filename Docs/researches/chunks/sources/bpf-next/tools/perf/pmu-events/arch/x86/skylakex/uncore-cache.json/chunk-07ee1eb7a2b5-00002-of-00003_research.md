## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`

This chunk is a partial JSON event table for Intel Skylake-X uncore cache/CHA performance monitoring events used by `perf` PMU event tooling. Each visible object describes one named hardware event or alias with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `Deprecated`, and human-readable descriptions.

Important visible event families include:

- `UNC_CHA_TxR_VERT_*`: vertical Common Mesh Stop egress events for insertions, occupancy, cycles-not-empty, NACKs, and starvation, split by ring/message class such as `AD`, `AK`, `BL`, `IV` and agent selectors like `AG0`/`AG1`.
- `UNC_CHA_UPI_CREDITS_ACQUIRED.*` and `UNC_CHA_UPI_CREDIT_OCCUPANCY.*`: UPI ingress credit allocation and occupancy events. Descriptions note that link selection is external to the event and only one UPI link can be monitored at a time.
- `UNC_CHA_VERT_RING_*_IN_USE.*`: vertical ring utilization events for `AD`, `AK`, `BL`, and `IV`, with directional/even/odd masks.
- `UNC_CHA_WB_PUSH_MTOI.*`, `UNC_CHA_WRITE_NO_CREDITS.*`, and `UNC_CHA_XSNP_RESP.*`: writeback handling, memory-controller credit stalls, and cross-snoop response classification.
- Many deprecated legacy aliases beginning with `UNC_C_` or `UNC_H_`, each pointing in `BriefDescription` to the newer `UNC_CHA_*` name while preserving older event encodings.

The key configuration contract is the mapping from symbolic `EventName` to hardware selector values. `EventCode` and `UMask` are hex strings consumed by perf’s PMU event parser. `Counter` constrains usable counters; most events allow `0,1,2,3`, while some occupancy-style events are limited to counter `0`. `Unit: "CHA"` marks all visible events as CHA uncore events, and `PerPkg: "1"` indicates package-scoped counting.

Dependencies are data-format rather than code-level: this file depends on perf’s pmu-events JSON schema and generation/parsing pipeline accepting these field names and string values. The visible chunk has no imports or executable logic.

Integration role: this file supplies Skylake-X event metadata so users can select named uncore cache events through `perf` instead of manually specifying raw event codes and masks. Deprecated entries provide backward compatibility for older event names while guiding users to newer `UNC_CHA_*` names.

Risks and caveats:

- This is a partial chunk: it begins and ends mid-file, so full JSON validity and complete event coverage cannot be confirmed here.
- Many entries are marked `Experimental`, so measurements may be less stable or less documented.
- Deprecated aliases remain present and may duplicate newer events; consumers should prefer the referenced `UNC_CHA_*` names.
- Some descriptions contain apparent wording issues or inconsistencies, such as “credits available” while describing “credits in use cycles,” and `IV_AG0`/`IV_AG1` naming in deprecated aliases despite newer `IV` names.
- UPI credit events require external link-selection setup; the event definition alone is not enough to monitor all links.

Study notes: treat this file as an ABI-like data table for hardware PMU programming. The important things to compare across entries are `EventCode`, `UMask`, counter constraints, and deprecation mapping, not the prose alone. For derived metrics such as average credit lifetime, the descriptions explicitly suggest pairing credit acquisition events with occupancy events.
