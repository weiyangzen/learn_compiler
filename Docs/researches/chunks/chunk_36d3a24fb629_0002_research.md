# Chunk Research: chunk_36d3a24fb629_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json`
Line range: 6510-7626

## Scope

This chunk is the final slice of the Emerald Rapids uncore interconnect PMU event JSON file. It starts inside the already-open `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` object and ends with the file's closing `]` array terminator at line 7626.

The content is data-only JSON. It defines the tail of one partial event object plus 107 complete event objects visible in this range, for 108 visible `EventName` entries. The visible unit split is 80 `UPI` events and 28 `UBOX` events. There are no functions, classes, local variables, loops, or executable branches in the file itself.

## APIs And Data Defined

The API surface is the set of perf PMU event records consumed by the `tools/perf/pmu-events` generator. Each event object uses the standard perf JSON keys visible in this chunk:

- `EventName`: exported event identifier, later lowercased by `jevents.py` for generated C tables.
- `BriefDescription` and sometimes `PublicDescription`: short and long help text exposed through perf event listings.
- `EventCode`: hardware event selector.
- `UMask`, `FCMask`, and `PortMask`: event qualifier fields when nonzero.
- `Counter`: legal programmable counter indexes.
- `Unit`: PMU unit name, here `UPI` or `UBOX`.
- `PerPkg`: package aggregation flag.
- `Experimental`: marks many events as experimental metadata.

Visible `UPI` event families:

- Receive path basic header match events for non-coherent bypass/standard traffic: `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB`, `.NCB_OPC`, `.NCS`, and `.NCS_OPC` at event code `0x05`.
- Receive queue latency and health events: `UNC_UPI_RxL_BYPASSED.SLOT0-2`, `UNC_UPI_RxL_INSERTS.SLOT0-2`, and `UNC_UPI_RxL_OCCUPANCY.SLOT0-2`.
- Receive CRC and retry/link-layer recovery events: `UNC_UPI_RxL_CRC_ERRORS` and `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT`.
- Receive credit consumption events for `VN0`, `VN1`, and `VNA`, with `UNC_UPI_RxL_CREDITS_CONSUMED_VNA` carrying explicit zero `FCMask` and `PortMask`.
- Receive flit classifications under `UNC_UPI_RxL_FLITS.*`, covering all data, all null, data, idle, LLCRD, LLCTRL, non-data, null, protocol headers, and slot 0/1/2 masks.
- Receive slot bypass route counters `UNC_UPI_RxL_SLOT_BYPASS.S0_RXQ1`, `.S0_RXQ2`, `.S1_RXQ0`, `.S1_RXQ2`, `.S2_RXQ0`, and `.S2_RXQ1`.
- Transmit L0/L0p power and clock-state events: `UNC_UPI_TxL0P_CLK_ACTIVE.*`, `UNC_UPI_TxL0P_POWER_CYCLES`, `UNC_UPI_TxL0P_POWER_CYCLES_LL_ENTER`, `UNC_UPI_TxL0P_POWER_CYCLES_M3_EXIT`, and `UNC_UPI_TxL0_POWER_CYCLES`.
- Transmit any-flit and valid-flit classification events under `UNC_UPI_TxL_ANY_FLITS.*` and `UNC_UPI_TxL_FLITS.*`.
- Transmit basic header match events under `UNC_UPI_TxL_BASIC_HDR_MATCH.*`.
- Transmit queue and VNA credit return events: `UNC_UPI_TxL_BYPASSED`, `UNC_UPI_TxL_INSERTS`, `UNC_UPI_TxL_OCCUPANCY`, `UNC_UPI_VNA_CREDIT_RETURN_BLOCKED_VN01`, and `UNC_UPI_VNA_CREDIT_RETURN_OCCUPANCY`.

Visible `UBOX` event families:

- Message receive classification: `UNC_U_EVENT_MSG.DOORBELL_RCVD`, `.INT_PRIO`, `.IPI_RCVD`, `.MSI_RCVD`, and `.VLW_RCVD`.
- M2U miscellaneous cycle counters under `UNC_U_M2U_MISC1.*`, `UNC_U_M2U_MISC2.*`, and `UNC_U_M2U_MISC3.*`, mostly single-counter events with bitmask-style `UMask` values.
- PHOLD timing: `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`.
- RACU and DRNG activity: `UNC_U_RACU_DRNG.PFTCH_BUF_EMPTY`, `.RDRAND`, `.RDSEED`, and `UNC_U_RACU_REQUESTS`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is JSON array order, which controls how the generator reads and emits the event table.

The indirect build and runtime flow is:

1. The perf PMU event build tooling reads this JSON file with Python `json.load`.
2. `tools/perf/pmu-events/jevents.py` converts each JSON dictionary to a `JsonEvent`.
3. `JsonEvent` lowercases `EventName`, maps `Unit` to a Linux PMU name, parses `EventCode`, and appends nonzero qualifier fields such as `UMask`, `FCMask`, and `PortMask` to the generated event string.
4. The generated PMU event tables are compiled into perf.
5. On Emerald Rapids systems matched through the x86 PMU map, perf exposes these names and encodings for `perf list`, event aliases, and user-requested measurements.

Within the data, event families use mask-based selection rather than code branching. Examples include slot masks `0x1`, `0x2`, `0x4`; flit class masks such as `0x8`, `0x10`, `0x20`, `0x40`, and `0x80`; combined masks such as `0xf`, `0x27`, `0x47`, `0x87`, and `0x97`; and opcode-match variants adding `0x100` to the non-opcode base masks.

## State And Data Effects

The JSON file itself has no mutable state and performs no I/O. Its state effect occurs when perf's generated event tables include these records.

Observable generated state includes:

- Event names and descriptions available to users through perf.
- Event selectors such as `event=0x05`, `event=0x03`, `event=0x04`, `event=0x02`, `event=0x42`, `event=0x4d`, `event=0x4e`, and `event=0x4f`.
- Qualifier strings such as `umask=0xe`, `umask=0x10e`, `umask=0xf`, `umask=0x97`, or slot-specific `umask=0x1/0x2/0x4`.
- PMU-unit routing derived from `Unit`: `UPI` becomes the generated uncore UPI PMU name, while `UBOX` is handled by the fallback `uncore_ubox` naming path in `jevents.py`.
- Package aggregation metadata from `PerPkg`.
- Counter availability metadata from `Counter`.

The events describe hardware state in UPI receive/transmit links, link power states, flit buffers, CRC/LLR recovery, credit flow, and UBOX message/M2U/RACU channels. They do not program those hardware counters by themselves; perf uses them as aliases and event encodings when a user selects an event.

## Dependencies

- Parsed by `sources/linux/tools/perf/pmu-events/jevents.py`, especially `JsonEvent.__init__`, which consumes `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `Unit`, `PerPkg`, `UMask`, `FCMask`, `PortMask`, and related fields.
- Emerald Rapids model selection is declared in `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` with `GenuineIntel-6-CF,v1.21,emeraldrapids,core`.
- Adjacent files in `sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/` provide other PMU event domains and metrics for the same model. This chunk covers only the uncore-interconnect tail.
- The Linux perf uncore PMU drivers must expose PMU names and format fields compatible with generated strings such as `event=`, `umask=`, `ch_mask=`, and `fc_mask=`.
- JSON validity depends on the full file, not this chunk alone. The first visible object starts before line 6510, and the closing array bracket appears at line 7626.

## Risks And Invariants

- The first visible event is partial in this chunk. Its `BriefDescription`, `Counter`, and `EventCode` are above line 6510, so chunk-local parsing from line 6510 alone is not valid JSON.
- Line 7626 closes the entire file array. Any merged per-file report must preserve that this chunk is the terminal chunk for this source file.
- `jevents.py` suppresses zero-valued qualifier fields when building event strings. The explicit zero `FCMask` and `PortMask` on `UNC_UPI_RxL_CREDITS_CONSUMED_VNA` are metadata in source but will not emit `fc_mask=` or `ch_mask=` qualifiers through the normal generator path.
- `EventName` values are lowercased by generation. Name collisions that differ only by case would collapse in generated lookup behavior.
- Many entries are marked `Experimental`; tooling or user documentation may treat these differently from stable events.
- Repeated event-code families depend on distinct masks. A typo in a single `UMask` can silently alias two names to the same hardware encoding or move a name to the wrong slot/flit/message class.
- Several descriptions encode operational guidance, such as using bypass versus flit counts to infer queueing, using occupancy with not-empty/insert events for averages, and using edge detect for L0/L0p transition counts. Losing `PublicDescription` text reduces perf's ability to explain correct interpretation.
- Some descriptions contain source typos or wording issues visible in this chunk, including `bypasssed`, `waitng`, `ProtDDR`, and a double period after `LLR_REQ_NACKs`. These are documentation-quality risks rather than parser errors.
- `Counter` differs by unit family: most `UPI` events allow `0,1,2,3`; message and PHOLD `UBOX` events allow `0,1`; many M2U/RACU DRNG events allow only `0`. Broadening or narrowing these lists changes scheduling constraints for perf.

## Unresolved Cross-Chunk References

- The complete `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` object begins before line 6510. The missing fields must be recovered from the previous chunk for full-object reporting.
- Earlier receive-path `UNC_UPI_RxL_ANY_FLITS.*` entries are visible immediately before this chunk and likely complete the receive flit taxonomy paired with the transmit `UNC_UPI_TxL_ANY_FLITS.*` events in this chunk.
- Earlier chunks likely contain the beginning and middle of `uncore-interconnect.json`, including other interconnect units and event families needed for whole-file summaries.
- Full generated output cannot be inferred from this chunk alone because event table naming, model grouping, metrics, and emitted C structure placement are controlled by `jevents.py`, mapfile metadata, and neighboring JSON files.
