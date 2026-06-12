# Chunk Research: chunk_aec89a2d4d34_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`
Line range: 10588-10668

## Scope

This chunk is the tail of the Snow Ridge X uncore I/O PMU event JSON table. It contains declarative event metadata consumed by Linux `perf` tooling; it does not define executable code, functions, classes, or runtime control structures.

The range starts inside the previous event object at the final fields of `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN`, then contains complete event objects for one BL vertical-ring event, two IV vertical-ring events, and four TGC vertical-ring events. It ends with the closing `]` for the top-level JSON array.

## APIs And Data Defined

- The public data API is the set of JSON event records recognized by the perf PMU event table generator and runtime event lookup. Each complete record maps a symbolic `EventName` to hardware selector fields and user-facing descriptions.
- The carried-in partial record at lines 10588-10590 is the end of `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` from the preceding chunk. Visible fields are `UMask: "0x1"` and `Unit: "M2PCIe"`.
- `UNC_M2P_VERT_RING_BL_IN_USE.UP_ODD` uses `EventCode: "0xb2"`, `UMask: "0x2"`, `Counter: "0,1,2,3"`, `Unit: "M2PCIe"`, `PerPkg: "1"`, and `Experimental: "1"`. It counts cycles where the vertical BL ring is in use at this ring stop for the up/odd direction-selection case.
- `UNC_M2P_VERT_RING_IV_IN_USE.DN` uses `EventCode: "0xb3"` and `UMask: "0x4"` for down-direction IV-ring use.
- `UNC_M2P_VERT_RING_IV_IN_USE.UP` uses `EventCode: "0xb3"` and `UMask: "0x1"` for up-direction IV-ring use.
- `UNC_M2P_VERT_RING_TGC_IN_USE.DN_EVEN` uses `EventCode: "0xb5"` and `UMask: "0x4"` for down/even TGC-ring use.
- `UNC_M2P_VERT_RING_TGC_IN_USE.DN_ODD` uses `EventCode: "0xb5"` and `UMask: "0x8"` for down/odd TGC-ring use.
- `UNC_M2P_VERT_RING_TGC_IN_USE.UP_EVEN` uses `EventCode: "0xb5"` and `UMask: "0x1"` for up/even TGC-ring use.
- `UNC_M2P_VERT_RING_TGC_IN_USE.UP_ODD` uses `EventCode: "0xb5"` and `UMask: "0x2"` for up/odd TGC-ring use.
- Every complete event in this chunk is package-scoped (`PerPkg: "1"`), marked experimental, and restricted to M2PCIe counters `0,1,2,3`.

## Control Flow

There is no direct control flow in this JSON range. The effective control flow is external:

- Perf build tooling parses this JSON array as architecture-specific PMU event metadata.
- Generated or loaded perf event tables expose the `EventName` strings to users and map them to the `EventCode`, `UMask`, `Unit`, counter constraints, and package-scoping attributes.
- At runtime, a perf command selecting one of these names resolves the JSON metadata into an uncore M2PCIe PMU event encoding, schedules it on one of counters 0-3, and reads the hardware counter.
- The descriptions document interpretation rather than execution. BL and TGC events distinguish up/down direction and even/odd ring selection; IV events expose only up/down masks and state that even/odd monitoring requires combining direction selections with adjacent event variants.

## State And Data Effects

- This chunk has no mutable program state and no side effects by itself.
- The records describe hardware counter state sampled by the M2PCIe uncore PMU. Selected events count cycles in which vertical BL, IV, or TGC rings are being used at a ring stop.
- The counted condition includes packets passing by and packets being sunk at the ring stop, but excludes packets being sent from the ring stop.
- The `Counter: "0,1,2,3"` field constrains scheduling to the four M2PCIe programmable counters known to this PMU unit.
- `PerPkg: "1"` means the events are package-level uncore measurements, not per-core events.
- `Experimental: "1"` signals these event definitions may be less stable or less generally supported than non-experimental perf events.
- The final `]` at line 10668 closes the top-level list, so any following consumer expects no more Snow Ridge X uncore I/O event records in this file.

## Dependencies

- The schema depends on Linux perf PMU event JSON conventions: fields such as `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, and `Experimental` must be understood by the perf event table generator and lookup code.
- The `Unit: "M2PCIe"` value depends on corresponding Snow Ridge X uncore PMU unit definitions, including counter availability and PMU naming in `counter.json` and perf's uncore discovery/support code.
- The event encodings depend on Snow Ridge X hardware definitions for M2PCIe vertical ring occupancy/use events. Perf only transports the `EventCode`/`UMask` pair; semantic correctness depends on Intel uncore documentation or source data used to generate this JSON.
- The BL/TGC public descriptions depend on ring topology concepts outside this chunk: clockwise/counter-clockwise rings, left/right side interpretation of UP and DN, first-half versus second-half CBo placement, and CBo identity.
- The IV descriptions refer to `UP_EVEN`, `DN_EVEN`, `UP_ODD`, and `DN_ODD` monitor combinations even though this chunk only contains `UP` and `DN` IV event names. That mapping must be reconciled with adjacent chunks or source documentation.
- JSON validity depends on the preceding chunk supplying the start of the partially visible `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` object and on this chunk's final array close matching the opening `[` at the start of the file.

## Risks And Invariants

- Event names are user-facing perf selectors. Renaming `UNC_M2P_VERT_RING_*` strings, changing suffixes, or altering case would break scripts and documentation that select these events by name.
- The `EventCode` and `UMask` pair is the critical hardware ABI. Copy/paste errors between up/down or even/odd variants would silently count a different physical ring path while leaving descriptions plausible.
- BL and TGC variants use the same direction/parity mask pattern: `UP_EVEN=0x1`, `UP_ODD=0x2`, `DN_EVEN=0x4`, `DN_ODD=0x8`. The visible TGC records preserve this invariant, and the partially visible BL `UP_EVEN` plus complete BL `UP_ODD` align with it.
- IV variants are different: only `UP=0x1` and `DN=0x4` are visible. The public text still discusses even/odd selection combinations, which is a documentation risk if users expect event names that are not present in this range.
- All complete records share `Counter: "0,1,2,3"`, `Unit: "M2PCIe"`, `PerPkg: "1"`, and `Experimental: "1"`. A single inconsistent field would change scheduling, scope, or stability expectations for one variant.
- The public descriptions contain inherited formatting and wording issues, including missing spaces after periods (`stop.We`), double spaces, and references such as "two rings in JKT" in a Snow Ridge X file. These do not break JSON parsing but can confuse generated documentation and users.
- Because this chunk ends the JSON array, a missing comma before an earlier object or an extra comma after the final object would invalidate the whole file. The visible tail correctly has commas between objects and no trailing comma before `]`.

## Unresolved Cross-Chunk References

- The beginning of `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` is before line 10588; this chunk only sees its `UMask` and `Unit`.
- The complete BL event group likely includes `DN_EVEN`, `DN_ODD`, and `UP_EVEN` records before this range. Their descriptions and masks are needed to verify the full BL mask matrix.
- The IV public descriptions refer to even/odd monitoring combinations using `UP_EVEN`, `DN_EVEN`, `UP_ODD`, and `DN_ODD`, but only `UP` and `DN` IV event names are visible here.
- The top-level JSON array opening and all earlier uncore I/O event records are outside this chunk.
- The perf code that parses these fields, resolves `M2PCIe`, enforces `Counter` constraints, and interprets `Experimental`/`PerPkg` is outside this source slice.
