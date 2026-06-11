## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`

This chunk is a partial JSON event table for Linux `perf` PMU events on Intel Cascade Lake X uncore CHA/cache hardware. It defines event metadata consumed by perf’s PMU event tooling: event names, event codes, unit masks, usable counters, package scope, experimental/deprecated flags, and user-facing descriptions.

Important visible schema fields are `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `BriefDescription`, `PublicDescription`, `PerPkg`, `Experimental`, and `Deprecated`. All visible non-deprecated active events use `Unit: "CHA"` and mostly `PerPkg: "1"`, meaning package-scoped CHA uncore events. `Counter` is usually `"0,1,2,3"`, but occupancy-style events such as `UNC_CHA_UPI_CREDIT_OCCUPANCY.*` and deprecated `UNC_C_TOR_OCCUPANCY.*` are restricted to counter `"0"`.

The active event families visible here cover several CHA subsystems:

- `UNC_CHA_TxR_VERT_*`: vertical ring egress occupancy, inserts, full/not-empty cycles, NACKs, and starvation. Variants encode ring class and agent, such as `AD_AG0`, `AK_AG1`, `BL_AG0`, and `IV`, with repeated `UMask` conventions like `0x1`, `0x10`, `0x2`, `0x20`, `0x4`, `0x40`, `0x8`.
- `UNC_CHA_UPI_CREDITS_ACQUIRED.*` and `UNC_CHA_UPI_CREDIT_OCCUPANCY.*`: UPI ingress credit acquisition and credit occupancy. Descriptions state these require selecting a UPI link through a link-select register and can monitor only one link at a time.
- `UNC_CHA_VERT_RING_*_IN_USE.*`: vertical AD/AK/BL/IV ring utilization, split by direction and even/odd where applicable.
- `UNC_CHA_WB_PUSH_MTOI.*`: writeback push handling to LLC versus memory.
- `UNC_CHA_WRITE_NO_CREDITS.*`: write credit exhaustion toward memory controllers `MC0_SMI0`, `MC1_SMI1`, and `EDC*_SMI*`.
- `UNC_CHA_XSNP_RESP.*`: core cross-snoop response classification, filtered by requester source (`ANY`, `CORE`, `EVICT`, `EXT`) and response state/forwarding pattern.

The latter half is dominated by compatibility aliases marked `"Deprecated": "1"`. These preserve older `UNC_C_*` and `UNC_H_*` event names while pointing users to newer `UNC_CHA_*` names in `BriefDescription`. Many deprecated aliases retain the same `EventCode`/`UMask` as their replacement, making them ABI/tooling-relevant for scripts or dashboards that still use legacy event names.

Dependencies are data-driven rather than code imports: correctness depends on perf’s JSON PMU event parser accepting these keys and on the kernel/perf PMU backend understanding the listed `Unit`, `EventCode`, and `UMask` encodings for Cascade Lake X CHA counters.

Risks and study notes:

- The provided chunk begins and ends mid-file, so JSON validity cannot be assessed from this chunk alone.
- Many descriptions contain wording inconsistencies, e.g. “Queue Is Full” entries whose public text says “Not Full,” and UPI occupancy descriptions saying credits “available” while brief text says “In Use Cycles.”
- Some active entries omit `Experimental` where nearby similar entries include it, such as `UNC_CHA_UPI_CREDIT_OCCUPANCY.VN0_BL_NCS`.
- Deprecated aliases are numerous and easy to confuse with active events; consumers should prefer `UNC_CHA_*` names unless intentionally testing backward compatibility.
- For analysis use, pair acquisition events with corresponding occupancy events when descriptions recommend average lifetime calculations, and respect counter restrictions such as occupancy events limited to counter `0`.
