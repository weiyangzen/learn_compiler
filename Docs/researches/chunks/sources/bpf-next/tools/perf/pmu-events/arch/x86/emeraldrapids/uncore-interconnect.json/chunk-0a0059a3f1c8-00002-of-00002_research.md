## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json`

This chunk is the tail of a perf PMU event JSON table for Emerald Rapids uncore interconnect monitoring. It defines event aliases consumed by Linux `perf` PMU tooling, mostly for `UPI` and `UBOX` units. Each object maps a human-readable `EventName` to hardware selector fields such as `EventCode`, optional `UMask`, usable `Counter` set, `Unit`, and package scope via `PerPkg`.

Important visible event families:

- `UNC_UPI_RxL_*`: receive-side UPI link events for header matching, flit counts, CRC errors, LLR resend requests, RxQ credit consumption, bypasses, inserts, occupancy, and slot bypass paths.
- `UNC_UPI_TxL*`: transmit-side UPI events for L0/L0p power cycles, clock-active causes, flit classes, header matching, TxQ bypass/inserts/occupancy, and VNA credit-return state.
- `UNC_U_EVENT_MSG.*`: UBOX message receive classes including VLW, MSI, IPI, doorbell, and interrupt-priority messages.
- `UNC_U_M2U_MISC*`: UBOX M2U channel/backpressure counters, mostly single-counter events with `EventCode` values `0x4d`, `0x4e`, and `0x4f`.
- `UNC_U_RACU_DRNG.*` and `UNC_U_RACU_REQUESTS`: UBOX RACU/DRNG request counters for `RDRAND`, `RDSEED`, prefetch-buffer-empty, and outstanding register requests.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`: PHOLD cycle accounting.

Most UPI events use counters `0,1,2,3`; UBOX events are more constrained, commonly `0,1` or only `0`. Many entries are marked `"Experimental": "1"`, which signals unstable or less validated event definitions to users and tooling. `PerPkg: "1"` appears throughout, indicating package-level attribution.

The key configuration pattern is repeated `EventCode` plus different `UMask` values. Examples include `UNC_UPI_RxL_FLITS.*` on `EventCode: 0x03`, `UNC_UPI_TxL_FLITS.*` on `0x02`, Tx any-flit events on `0x4A`, and UBOX message events on `0x42`. Slot masks use `0x1`, `0x2`, and `0x4`; type masks include data, LLCRD, LLCTRL, NULL, protocol header, and aggregate combinations such as `ALL_DATA`, `NON_DATA`, and `ALL_NULL`.

Integration-wise, this file supplies perf’s Emerald Rapids uncore event metadata. The generated perf event aliases depend on consistent `EventName`, `EventCode`, `UMask`, `Unit`, and counter constraints. Users can then select symbolic names instead of manually encoding raw PMU events.

Risks and study notes:

- This is a partial chunk; the first visible text begins mid-entry, so full JSON validity and earlier context are not visible here.
- Several events have sparse descriptions where `BriefDescription` is just the event name, limiting user-facing documentation quality.
- Header-match events encode complex match semantics in `UMask`; the descriptions warn that opcode matching should be disabled when message-class matching is disabled.
- Some descriptions contain typos or duplicated wording, such as `bypasssed`, `waitng`, and `ProtDDR`; these do not affect raw event programming but may surface in perf help text.
- Aggregate masks require care: slot-selection bits and packet-type bits combine, and some descriptions state slot-specific behavior, such as LLCRD only applying to slot 2.
