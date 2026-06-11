## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`

**Purpose:** Partial JSON event table for Skylake-X uncore interconnect PMU events, specifically many `M3UPI` events. The entries describe hardware performance counters for UPI/mesh ingress, egress, arbitration, credit, flit, ring, bypass, starvation, and occupancy behavior.

**Important symbols/configuration:** Each visible event object uses fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `BriefDescription`, and sometimes `PublicDescription`. All visible events use `Unit: "M3UPI"` and most are `PerPkg: "1"` plus `Experimental: "1"`. Counters are usually `0,1,2`, but some occupancy/snoop fanout events are restricted to `Counter: "0"`.

**Major visible event families:**
- `UNC_M3UPI_RING_*`: horizontal/vertical ring bounces, sink starvation, source throttle.
- `UNC_M3UPI_RxC_*`: receive-side arbitration, credit occupancy, ingress queues, flit generation/slotting, packing misses, VNA credits, SMI3 prefetch handling.
- `UNC_M3UPI_RxR_*`: transgress ingress allocations, occupancy, bypass, credit starvation, busy starvation.
- `UNC_M3UPI_STALL_NO_TxR_*`: stalls waiting for horizontal transgress credits by AD/BL agent and transgress index.
- `UNC_M3UPI_TxC_*`: transmit-side AD/BL/AK FlowQ activity, speculative arbitration, arbitration failures, snoop fanout.
- `UNC_M3UPI_TxR_*`: vertical/horizontal CMS egress occupancy, inserts, not-empty/full cycles, bypass, NACKs, ADS use, starvation.
- `UNC_M3UPI_UPI_PEER_*`: peer AD/BL credit-empty states.
- `UNC_M3UPI_VERT_RING_*`: vertical AD/AK/BL/IV ring in-use counters.
- `UNC_M3UPI_VN0_CREDITS_USED.*`: VN0 credit consumption by message class.

**Dependencies/integration role:** This is declarative PMU metadata. The path places it under perf’s `pmu-events` architecture data, so its role is to let tooling map human-readable event names to raw uncore event encodings (`EventCode` plus `UMask`) and counter constraints. The schema is plain JSON object entries; correctness depends on exact strings and numeric encodings matching hardware documentation.

**Risks/edge cases:** This chunk begins and ends mid-file, so JSON validity cannot be assessed from the excerpt alone. Several visible descriptions appear mismatched with names, for example BL insert/credit-empty entries whose `BriefDescription` labels mention different message classes than their `EventName`. Some descriptions also appear copy-pasted or inconsistent, such as VN0 occupancy descriptions referencing VN1, and vertical “full” descriptions saying “Not Full.” Consumers may not care, but user-facing perf help text can become misleading.

**Study notes:** The naming convention encodes hierarchy: unit prefix `UNC_M3UPI`, block direction like `RxC`, `RxR`, `TxC`, `TxR`, then event family, then a qualifier after `.`. `EventCode` groups a family, while `UMask` selects subconditions such as VN, ring type, message class, agent, or transgress index. Occupancy, inserts, and cycles-not-empty events are intended to be paired for derived metrics such as average queue occupancy or latency, as stated in several `PublicDescription` fields.
