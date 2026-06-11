## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json`

This chunk is a JSON PMU event table fragment for Sapphire Rapids uncore interconnect monitoring in Linux `perf`. It defines event descriptors consumed by perf’s PMU event tooling, mainly for UPI link-layer traffic/power/queue behavior and UBOX message or miscellaneous uncore activity.

Important visible configuration fields:

- `EventName`: canonical perf event names such as `UNC_UPI_RxL_FLITS.DATA`, `UNC_UPI_TxL_FLITS.ALL_DATA`, `UNC_UPI_RxL_CRC_ERRORS`, and `UNC_U_EVENT_MSG.MSI_RCVD`.
- `EventCode`: hardware event selector, for example `0x02` for Tx flits, `0x03` for Rx flits, `0x04`/`0x05` for Tx/Rx basic header match, and `0x42` for some UBOX events.
- `UMask`: qualifier bits selecting slots, flit classes, message classes, opcode match modes, or subconditions.
- `Counter`: allowed counter indexes, commonly `0,1,2,3` for UPI and sometimes only `0` or `0,1` for UBOX.
- `Unit`: visible units are `UPI` and `UBOX`.
- `PerPkg`: set to `"1"` throughout this chunk, indicating package-scoped events.
- `Experimental`: many events are marked experimental.
- `PublicDescription`: richer user-facing descriptions for many, but not all, events.
- `FCMask` and `PortMask`: visible only on `UNC_UPI_RxL_CREDITS_CONSUMED_VNA`, both set to zero.

The UPI events are organized around receive and transmit paths. Rx-side entries cover header matching, flit classes, CRC/LLR behavior, consumed credits, RxQ inserts, bypasses, occupancy, and slot bypass combinations. Tx-side entries cover L0/L0p power cycles, active L0p clock causes, any-flit classification, header matching, TxQ bypasses, flits, inserts, and occupancy. UBOX entries cover received messages such as VLW, MSI, IPI, interrupts, and doorbells, plus M2U miscellaneous credit/full/empty-cycle conditions, PHOLD cycles, RACU DRNG activity, and RACU request occupancy.

Dependencies are schema-level rather than code-level in this chunk: the file depends on perf’s PMU event JSON ingestion expecting these exact field names and string encodings for event selectors, masks, counters, package scope, and unit names. The event names and unit names also need to match perf’s generated event lookup and the kernel-exposed uncore PMU naming for Sapphire Rapids.

Integration role: this data enables `perf list`, event alias resolution, and user selection of named uncore events without manually entering raw event codes and masks. The descriptions also document how to combine related events, for example using Rx/Tx occupancy with inserts or not-empty cycles to estimate queue lifetime or average occupancy.

Risks and caveats visible in the chunk:

- The chunk starts mid-entry, so full-file JSON validity cannot be established from this partial view alone.
- Several entries have only `BriefDescription` and no `PublicDescription`, reducing user-facing explanation.
- Many events are `Experimental`, so semantics may be less stable or less validated.
- Some descriptions contain typos or wording issues, such as `bypasssed`, `waitng`, and `ProtDDR`.
- Header-match events encode complex behavior in `UMask`; incorrect use of message-class and opcode enable bits could produce misleading counts.
- Slot-mask semantics matter: several flit events count based on slot mask bits, and data flits may count 0-3 depending on enabled slots.
- Counter constraints vary by unit/event; tools or users must not assume every event can use every counter.

Study notes: read these entries as hardware aliases, not executable logic. The key learning value is how uncore interconnect behavior is exposed to perf: event code selects the hardware counter function, `UMask` refines the counted condition, `Unit` chooses the PMU block, and descriptions explain interpretation and valid event combinations.
