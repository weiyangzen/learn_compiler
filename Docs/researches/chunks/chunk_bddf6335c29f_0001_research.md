# Chunk Research: chunk_bddf6335c29f_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-interconnect.json`
Line range: 1-3920

## Scope

This chunk is the first 3,920 lines of the Haswell-EP/HaswellX perf PMU event table for uncore interconnect units. The full source file is a JSON array consumed by the Linux `perf` PMU event generation path; this chunk contains the opening `[` and 398 complete event objects, then starts one more SBOX event object at lines 3919-3920.

The content is data-only. It defines event metadata for Intel uncore PMUs and contains no functions, classes, executable code, or local algorithms.

## APIs and Event Schema

Each complete object in this chunk exposes one perf event definition using the pmu-events JSON schema:

- `EventName` is the user-visible perf event name, such as `UNC_I_TRANSACTIONS.READS`, `UNC_Q_TxL_FLITS_G1.HOM_REQ`, `UNC_R3_VNA_CREDITS_REJECT.SNP`, or `UNC_S_RxR_CRD_STARVED.IFV`.
- `EventCode` and optional `UMask` encode the hardware event selector and unit mask programmed by perf.
- `Counter` lists the counter indexes that can count the event. IRP and R3QPI entries generally use `0,1`; QPI and SBOX entries generally use `0,1,2,3`, with a few R3QPI occupancy events restricted to counter `0`.
- `Unit` names the uncore PMU block. Complete records in this chunk are split across 55 `IRP`, 149 `QPI`, 147 `R3QPI`, and 47 `SBOX` events.
- `PerPkg` is consistently `1`, indicating package-scoped uncore events.
- `BriefDescription` and `PublicDescription` provide short and detailed descriptions shown through perf tooling.

Visible event families include:

- `UNC_I_*` IRP events for inbound request pipe activity: cache total occupancy, coherent operation types, miscellaneous fast/slow path activity, RxR queue inserts/full/occupancy, snoop responses, inbound transaction type filters, and TxR egress credit stalls.
- `UNC_Q_*` QPI link-layer events: QPI clocks, cluster trigger output counts, Direct2Core success/failure causes, link power-state cycles, Rx/Tx flit buffer bypass/occupancy/inserts, CRC/LLR stalls, flit-class counts, VN0/VN1/VNA credit consumption, Rx stalls, Tx credit acquired/occupancy, and VNA credit returns.
- `UNC_R3_*` R3QPI bridge/ring events: clock ticks, CBo/HA/R2/QPI credit-empty filters, IOT backpressure and CTS status, ring AD/AK/BL/IV usage, sink starvation, RxR cycles-not-empty/inserts/occupancy, SBo credit acquisition/occupancy, no-SBo-credit stalls, TxR NACKs, and VN0/VN1/VNA credit used/reject/acquired events.
- `UNC_S_*` SBOX events at the start of the SBOX section: bounce control, SBOX clock ticks, fast-path asserted cycles, ring AD/AK/BL/IV usage, ring bounce/sink-starved filters, RxR busy-starved filters, bypass filters, and the beginning of RxR credit-starved filters.

## Control Flow

There is no runtime control flow in this chunk. Selection behavior is declarative:

- perf/jevents reads each JSON object and converts fields into generated PMU event tables.
- `EventCode` plus `UMask` select the underlying hardware event and subevent.
- Suffixes on `EventName` model logical filters, for example message classes (`DRS`, `HOM`, `NCB`, `NCS`, `NDR`, `SNP`), virtual networks (`VN0`, `VN1`, `VNA`, `VN_SHR`), ring directions (`CW`, `CCW`, `UP`, `DOWN`), and queue/ring lanes (`AD`, `AK`, `BL`, `IV`).
- Some descriptions explicitly define analytical relationships rather than code flow, such as using occupancy with inserts or cycles-not-empty to calculate average lifetime or average occupancy.

## State and Data Model

The modeled state is HaswellX uncore interconnect hardware state:

- IRP state covers request occupancy, inbound transaction classes, coherency operations, snoop responses, queue allocation/full/occupancy, and egress credit stalls toward R2PCIe/switch paths.
- QPI state covers link power modes, flit transfer classes, link-layer retry/CRC behavior, flit buffer pressure, message-class virtual-network credits, Direct2Core routing, and QPI egress credit availability.
- R3QPI state covers bridge/ring transfer pressure between CBo/HA/R2/QPI/SBo blocks, credit pools, backpressure, NACKs, ring direction usage, and VN credit fallback/rejection.
- SBOX state covers SBo ring usage, bounces, sink starvation, ingress busy/credit starvation, and bypass behavior.

The JSON objects are effectively a hardware ABI for perf event naming and encoding. Numeric encodings and event names must match the processor PMU specification and the kernel perf driver expectations.

## Dependencies

- The file belongs to the Linux perf pmu-events tree for `arch/x86/haswellx`; `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps `GenuineIntel-6-3F` to the `haswellx` model directory.
- `sources/linux/tools/perf/pmu-events/jevents.py` is the generator that consumes these JSON records and emits generated C tables. Its `unit_to_pmu()` mapping falls back from `Unit` strings to PMU names such as `uncore_irp`, `uncore_qpi`, `uncore_r3qpi`, and `uncore_sbox`.
- The hardware semantics depend on HaswellX uncore PMU support in perf and on kernel uncore PMU instances exposing matching counters and format fields.
- The event descriptions reference architectural concepts not defined in this chunk, including IRP, QPI, R3/BGF, SBo, CBo, HA, R2PCIe, VNA/VN0/VN1, DRS/HOM/NCB/NCS/NDR/SNP, AD/AK/BL/IV rings, L0/L0p/L1, LLR, and Direct2Core/RBT.

## Risks

- Lines 1-3920 are not standalone valid JSON: the chunk ends after the opening fields of an `UNC_S_RxR_CRD_STARVED.IV` object, with the remaining fields and closing braces in the next chunk.
- Renaming an `EventName`, changing `EventCode`/`UMask`, changing `Counter`, or changing `Unit` can silently break perf event lookup or program the wrong hardware selector.
- Several events share an `EventCode` and differ only by `UMask`; preserving those masks is essential for correct subevent filtering.
- Some descriptions contain likely source spelling/wording defects, such as `PCIDCAHin5t`, `bypasssed`, `Sbo`, and "Ingress but unable". These are user-visible documentation strings but may be intentionally inherited from vendor material.
- Some brief descriptions appear duplicated or mismatched with event names in the R3QPI NACK area, for example `UNC_R3_TxR_NACK.UP_AD`, `UP_AK`, and `UP_BL` have descriptions that mention different rings/directions. Treat as data quality risk requiring hardware manual or upstream comparison before editing.
- Analytical descriptions are easy to misinterpret: occupancy events accumulate per-cycle occupancy, while insert/acquired/used/reject events count occurrences; derived latency or bandwidth calculations require pairing the correct event families.

## Unresolved Cross-Chunk References

- The file's JSON array continues after this chunk through line 4392. The closing array bracket and final 48 event objects are outside the requested line range.
- The event object that starts at line 3919 with `BriefDescription: "Injection Starvation; IV"` is incomplete in this chunk; its `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, `Unit`, and closing delimiters are in the next chunk.
- The rest of the SBOX section is outside this chunk, including remaining `UNC_S_RxR_INSERTS`, `UNC_S_RxR_OCCUPANCY`, SBOX TxR credit/acquired/occupancy, and any later SBOX event families.
- Use sites and generated output are outside this chunk; validating whether these events appear correctly in `perf list` requires running the pmu-events generation path and checking the generated `pmu-events.c` tables.
