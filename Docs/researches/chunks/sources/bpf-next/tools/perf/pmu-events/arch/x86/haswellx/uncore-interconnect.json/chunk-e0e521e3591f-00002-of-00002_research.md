## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-interconnect.json`

Partial JSON event table for Haswell-EP/Haswell-X uncore interconnect PMU events consumed by `perf` PMU event tooling. The visible chunk defines SBOX and UBOX events as JSON objects with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and sometimes `PublicDescription`.

Important visible event groups:

- `UNC_S_RxR_*` SBOX ingress/ring receive events:
  - `UNC_S_RxR_INSERTS.*` with `EventCode: 0x13`
  - `UNC_S_RxR_OCCUPANCY.*` with `EventCode: 0x11`
  - `UNC_S_RxR_CRD_STARVED.IV` with `EventCode: 0x14`
  - Variants split traffic/classes by `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, `IV`.
- `UNC_S_TxR_*` SBOX egress/ring transmit events:
  - `UNC_S_TxR_ADS_USED.AD|AK|BL` with `EventCode: 0x4`
  - `UNC_S_TxR_INSERTS.*` with `EventCode: 0x2`
  - `UNC_S_TxR_OCCUPANCY.*` with `EventCode: 0x1`
  - `UNC_S_TxR_STARVED.AD|AK|BL|IV` with `EventCode: 0x3`
- `UNC_U_*` UBOX events:
  - `UNC_U_CLOCKTICKS`, with no visible `EventCode`
  - `UNC_U_EVENT_MSG.DOORBELL_RCVD`
  - `UNC_U_FILTER_MATCH.*`
  - `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`
  - `UNC_U_RACU_REQUESTS`
  - `UNC_U_U2C_EVENTS.*`

Configuration details are mostly declarative PMU encoding: `EventCode` and `UMask` encode the hardware event selector, `Counter` restricts usable counters, `Unit` maps the event to `SBOX` or `UBOX`, and `PerPkg: "1"` marks package-level counting. Most SBOX events expose counters `0,1,2,3`; UBOX events expose counters `0,1`.

Dependencies are data-schema level rather than code-level: this file depends on the `perf` pmu-events JSON conventions and the consuming generator/parser understanding fields like `EventName`, `EventCode`, `UMask`, `Unit`, and `PerPkg`.

Integration role: this is a source data file used to make named uncore hardware events available to `perf` users on x86 Haswell-X class systems. Event names become user-facing symbolic aliases for low-level uncore PMU encodings.

Risks and caveats:

- The chunk begins mid-object, so the first visible entry is incomplete and cannot be validated from this excerpt alone.
- Some events lack `PublicDescription`, leaving only terse `BriefDescription`.
- `UNC_U_CLOCKTICKS` has no visible `EventCode`; this may be intentional for a special fixed event, but cannot be confirmed from this chunk.
- Repeated descriptions and close event names make copy/paste mistakes plausible; verify `EventCode`/`UMask` combinations against vendor PMU documentation when changing.
- JSON values are all strings, including numeric-looking fields, which must match the expected pmu-events schema style.

Study notes: read these entries as hardware counter aliases. The key relationship is `EventName` -> `{Unit, Counter, EventCode, UMask}`. SBOX entries describe ring ingress/egress allocation, occupancy, and starvation behavior; UBOX entries describe uncore-to-core messages, filter matches, PHOLD cycles, and register/channel request tracking.
