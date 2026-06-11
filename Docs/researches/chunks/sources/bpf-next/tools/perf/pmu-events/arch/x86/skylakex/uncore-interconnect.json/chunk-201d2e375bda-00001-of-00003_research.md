## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`

This chunk is a partial JSON PMU event table for SkylakeX uncore interconnect performance events. It defines event metadata consumed by perf-style PMU event tooling: event names, event/select codes, unit masks, valid counters, package scope, and human descriptions.

Important schema keys visible here:

- `EventName`: public symbolic event name, mostly `UNC_I_*`, `UNC_M2M_*`, and `UNC_M3UPI_*`.
- `EventCode`: hardware event selector, usually hex strings such as `0x10`, `0x80`, `0xA7`.
- `UMask`: unit mask selecting sub-events; many families share an `EventCode` and differ only by `UMask`.
- `Unit`: uncore PMU block, notably `IRP`, `M2M`, and `M3UPI`.
- `Counter`: allowed counter indexes, commonly `0,1`, `0,1,2,3`, or narrower cases like `0`.
- `PerPkg`: package-scoped events; all visible entries set `"1"`.
- `Experimental`: marks many events as experimental.
- `Deprecated`: present on older RPQ/WPQ credit events that point to replacement event names.

The visible event families cover IRP inbound/outbound/cache/coherency activity, M2M mesh-to-memory queues, credits, rings, directory lookups/updates, iMC reads/writes, trackers, and M3UPI equivalents for UPI-facing mesh behavior. Repeated naming patterns encode dimensions such as agent (`AG0`, `AG1`), transgress index (`TGR0`-`TGR5`), channel (`CH0`-`CH2`), ring type (`AD`, `AK`, `BL`, `IV`), direction (`HORZ`, `VERT`, `UP`, `DN`, `LEFT`, `RIGHT`), and queue state (`INSERTS`, `OCCUPANCY`, `CYCLES_FULL`, `CYCLES_NE`, `NO_CREDIT_*`, `STARVED`).

Dependencies are data-level rather than code-level: this file depends on the expected PMU event JSON schema and on consumers preserving string-valued numeric fields. It is ABI/tooling-relevant because event names, masks, counter constraints, and deprecation markers become user-visible perf event selectors.

Integration role: as an architecture/model-specific event catalog under `tools/perf/pmu-events/arch/x86/skylakex`, it supplies SkylakeX uncore interconnect event definitions for perf’s event lookup/generation path. The `Unit` field determines which uncore PMU block the event belongs to, while `EventCode` plus `UMask` determine the hardware programming value.

Risks and sharp edges:

- This is chunk `00001-of-00003`; it ends mid-object at an `EventName` field, so this excerpt is not standalone valid JSON.
- Many events are marked `Experimental`; downstream tools or users should treat names/semantics as less stable.
- Deprecated entries remain present and point to replacements; tooling should preserve `Deprecated` handling.
- Some descriptions contain typos or odd wording, e.g. `PCIDCAHin5t`, “prefect queue,” and descriptions saying “Not Full” for `CYCLES_FULL`.
- Similar names differ subtly, such as `CRD` vs `CREDITS`, `CHN` vs `CH`, `M2M` vs `M3UPI`; consumers should match exact strings.
- Some events omit `UMask` or even `EventCode` in visible data, for example `UNC_M2M_CLOCKTICKS` lacks `EventCode`; consumers must tolerate model-specific clocktick conventions if supported.
- Composite masks like `0x7e`, `0x88`, `0xa0`, and `0x3` encode combined conditions and should not be normalized without schema knowledge.

Study notes: read this file as a declarative hardware-event catalog, not executable logic. Useful patterns are pairs of `INSERTS` plus `OCCUPANCY` for average residency/latency-style analysis, `CYCLES_FULL`/`CYCLES_NE` for queue pressure, and credit/starvation events for ring or mesh bottleneck diagnosis. The M2M and M3UPI sections intentionally mirror many CMS/ring event families with different counter availability.
