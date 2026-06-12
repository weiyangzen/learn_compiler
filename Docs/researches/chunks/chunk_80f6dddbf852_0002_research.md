# Chunk Research: chunk_80f6dddbf852_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json`
Line range: 3890-4452

## Scope

This chunk is the tail of the Broadwell X uncore interconnect PMU event JSON array used by Linux perf. It covers SBOX ring ingress and egress events from the middle of the `UNC_S_RxR_BYPASS` family through the end of the file, then switches to UBOX fixed-counter, message, filter, PHOLD, RACU, and U2C monitor events.

The requested range starts inside an event object: line 3889 contains the missing opening `BriefDescription` for `UNC_S_RxR_BYPASS.BL_BNC`, while lines 3890-3896 contain the rest of that object. The range ends at the file-level closing `]`, so this chunk contains the final JSON objects for the file but is not a standalone valid JSON document by itself.

## APIs And Data Defined

The data API is the perf PMU event table schema consumed by `tools/perf/pmu-events/jevents.py` and compiled into generated `pmu-events.c` tables. Each visible event object uses string-valued fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `PerPkg`, `Unit`, `BriefDescription`, and sometimes `PublicDescription`.

Visible SBOX event families:

- `UNC_S_RxR_BYPASS.*` on `EventCode` `0x12`, continuing the ingress bypass family with `BL_BNC`, `BL_CRD`, and `IV`. These use counters `0,1,2,3`, `PerPkg` `1`, unit `SBOX`, and masks `0x8`, `0x4`, and `0x20`.
- `UNC_S_RxR_CRD_STARVED.*` on `EventCode` `0x14`, covering ingress credit starvation for `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, `IFV`, and `IV`. The mask set is `0x2`, `0x1`, `0x10`, `0x8`, `0x4`, `0x40`, and `0x20`.
- `UNC_S_RxR_INSERTS.*` on `EventCode` `0x13`, covering ingress allocations for `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, and `IV`.
- `UNC_S_RxR_OCCUPANCY.*` on `EventCode` `0x11`, covering ingress buffer occupancy for the same `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, and `IV` channels.
- `UNC_S_TxR_ADS_USED.*` on `EventCode` `0x4`, covering `AD`, `AK`, and `BL`; these objects do not include `PublicDescription`.
- `UNC_S_TxR_INSERTS.*` on `EventCode` `0x2`, covering egress allocations for `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, and `IV`.
- `UNC_S_TxR_OCCUPANCY.*` on `EventCode` `0x1`, covering egress buffer occupancy for `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, and `IV`.
- `UNC_S_TxR_STARVED.*` on `EventCode` `0x3`, covering egress injection starvation onto the `AD`, `AK`, `BL`, and `IV` rings.

Visible UBOX event families:

- `UNC_U_CLOCKTICKS`, a fixed counter event using `Counter` `FIXED`, `EventCode` `0xff`, `PerPkg` `1`, and unit `UBOX`.
- `UNC_U_EVENT_MSG.DOORBELL_RCVD` on `EventCode` `0x42`, counter set `0,1`, mask `0x8`, and a description that references filtering by `NCUPMONCTRLGLCTR.ThreadID`.
- `UNC_U_FILTER_MATCH.*` on `EventCode` `0x41`, with variants `DISABLE`, `ENABLE`, `U2C_DISABLE`, and `U2C_ENABLE` using masks `0x2`, `0x1`, `0x8`, and `0x4`.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK` on `EventCode` `0x45`, mask `0x1`, with source `CoreID` filtering semantics in the description.
- `UNC_U_RACU_REQUESTS` on `EventCode` `0x46`; this object has no `UMask`.
- `UNC_U_U2C_EVENTS.*` on `EventCode` `0x43`, with variants `CMC`, `LIVELOCK`, `LTERROR`, `MONITOR_T0`, `MONITOR_T1`, `OTHER`, `TRAP`, and `UMC` using masks `0x10`, `0x4`, `0x8`, `0x1`, `0x2`, `0x80`, `0x40`, and `0x20`.

## Control Flow

There is no executable control flow in this JSON chunk. Its control effect is build-time and runtime data flow through perf's PMU event pipeline:

1. The perf build includes JSON files under `tools/perf/pmu-events/arch`.
2. `jevents.py` parses event objects, normalizes fields such as `EventName`, `EventCode`, `UMask`, `BriefDescription`, and `PublicDescription`, and emits generated C event tables.
3. Perf commands such as `perf list` and event lookup paths use the generated table to expose symbolic events for the Broadwell X model.
4. When a user requests one of these symbolic events, perf maps it to the uncore PMU unit, event selector, unit mask, counter constraints, and per-package scope described in this data.

Within the data itself, ordering groups related unit-mask variants together. Consumers should not require the chunk-local order for syntax, but the surrounding file uses ordering to keep event families readable and to align related masks under shared `EventCode` values.

## State And Data Effects

This chunk has no mutable program state. It defines static metadata that later affects perf's generated event tables and user-visible event discovery.

Relevant state encoded by the chunk includes:

- PMU unit selection via `Unit`: SBOX entries target Broadwell X S-box uncore PMUs; UBOX entries target the U-box uncore PMU.
- Counter availability via `Counter`: SBOX entries use general counters `0,1,2,3`, most UBOX entries use counters `0,1`, and `UNC_U_CLOCKTICKS` uses the dedicated fixed counter.
- Package aggregation via `PerPkg`: all visible events are per-package events.
- Hardware select values via `EventCode` and optional `UMask`.
- User-facing descriptions via `BriefDescription` and `PublicDescription`. Missing `PublicDescription` is allowed and leaves perf with the short description only.

The file validates as full JSON when parsed from line 1 through line 4452. The requested slice alone does not validate because the first visible object is missing its opening key and the enclosing array start is in an earlier chunk.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the direct generator that reads this JSON schema and emits C tables for perf.
- `sources/linux/tools/perf/pmu-events/Build` wires the PMU event generation into the perf build, including model-specific arch data under `pmu-events/arch`.
- `sources/linux/tools/perf/pmu-events/pmu-events.h` defines generated table structures consumed by perf utility code.
- `sources/linux/tools/perf/util/pmu.c`, `sources/linux/tools/perf/builtin-list.c`, and test code under `sources/linux/tools/perf/tests/pmu-events.c` consume or verify generated PMU event data.
- The model binding for this file is outside the chunk, normally through the x86 PMU event mapfile and Broadwell X directory layout under `sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/`.
- Hardware semantics depend on Intel Broadwell X uncore PMU documentation for SBOX and UBOX event codes, unit masks, counter constraints, and filter-register meanings.

## Risks And Invariants

- JSON syntax is a whole-file invariant. Because this chunk starts mid-object, chunk-local syntax checks are misleading; full-file validation is required.
- `EventName` strings are part of perf's user-facing API. Renaming any visible event can break scripts, documentation, or saved perf command lines that rely on symbolic event names.
- `EventCode` and `UMask` values must match the hardware PMU encodings. A wrong mask can silently count a different ring channel or UBOX condition while still building successfully.
- `Unit` must remain aligned with the event family. Accidentally moving SBOX events to `UBOX`, or vice versa, would route the event to the wrong uncore PMU.
- `Counter` constraints encode hardware availability. Treating `FIXED` as a programmable counter, or expanding UBOX `0,1` events to SBOX-style `0,1,2,3`, would produce invalid scheduling behavior.
- `PerPkg` is consistently `1` in this chunk; changing it would alter aggregation and display semantics for multi-socket systems.
- Some descriptions contain wording issues from the source data, for example the ingress starvation text says "the Ingress but unable to forward"; tooling should preserve these strings unless there is an intentional upstream data correction.
- Several event objects omit `PublicDescription`, notably `UNC_S_TxR_ADS_USED.*`, `UNC_U_CLOCKTICKS`, and possibly maskless `UNC_U_RACU_REQUESTS` has no `UMask`. These omissions appear schema-supported and should not be treated as local corruption without cross-file schema review.

## Unresolved Cross-Chunk References

- Lines before 3890 contain the beginning of the file, the opening array, earlier IRP/QPI/R2PCIe/R3QPI/SBOX families, and the start of the `UNC_S_RxR_BYPASS.BL_BNC` object. A merged report should include those earlier families and restore the complete object boundary.
- The immediately preceding SBOX chunk contains `UNC_S_RxR_BUSY_STARVED.*` and the `AD_BNC`, `AD_CRD`, and `AK` variants of `UNC_S_RxR_BYPASS`; this chunk only sees the tail of the bypass family.
- The x86 model map that associates Broadwell X CPU identifiers with this directory is outside this chunk.
- Generated `pmu-events.c` output is outside this source file, so exact transformed field names, lowercasing behavior, and final C table placement must be verified from `jevents.py` or generated build artifacts.
- Hardware documentation is outside the repository chunk. Correctness of Broadwell X SBOX/UBOX event encodings cannot be proven from this JSON alone.
