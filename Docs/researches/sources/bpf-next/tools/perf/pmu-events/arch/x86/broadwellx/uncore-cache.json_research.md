# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-cache.json

Source group: `group-004472-be8e346bd780`
Grouped report: `Docs/researches/groups/group-004472-be8e346bd780_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-cache.json`
- **Purpose:** Declarative PMU event catalog for Broadwell-X uncore monitoring, primarily `CBOX` and `HA` units. It maps human-facing perf event names to low-level encodings, masks, filters, counter constraints, and descriptive help text.

- **Important symbols/configuration:** Each object is an event definition with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, optional `Filter`, optional `ScaleUnit`, and descriptions. The file covers several major families:
  - `LLC_MISSES.*` / `LLC_REFERENCES.*`: derived aliases over `unc_c_tor_inserts` using opcode filters like `filter_opc=0x182`.
  - `UNC_C_*`: CBOX cache lookup, TOR insert/occupancy, ring usage/bounces/starvation, ingress/egress queue retries, LRU, victimization, SBO credit usage.
  - `UNC_H_*`: HA request flow, directory lookups/updates, HitMe cache activity, snoop responses, tracker occupancy, QPI/iMC credit pressure, TAD region traffic, HA ring egress state.
  - `Counter` values encode availability restrictions; several occupancy events are counter-0-only, while most others allow `0,1,2,3`.
  - `PerPkg: "1"` marks package-scoped events. `ScaleUnit: "64Bytes"` appears on byte-traffic-like counts.
  - Some events intentionally require extra MSR programming via `Filter` or through described fields such as `Cn_MSR_PMON_BOX_FILTER.{opc,nid}`.

- **Dependencies:** Depends on the perf PMU-events JSON schema implied by these keys and on Broadwell-X uncore hardware semantics. The descriptions explicitly rely on hardware register fields like `Cn_MSR_PMON_BOX_FILTER`, `Cn_MSR_PMON_BOX_FILTER1`, `CBoGlCtrl`, RTID/NID matching, and ring/QPI/iMC credit concepts.

- **Integration role:** This file is data, not executable logic. It likely feeds perf’s event-table generation/loading for x86 Broadwell-X so users can request named uncore events instead of raw encodings. The derived `LLC_*` aliases are especially integration-friendly because they package `EventCode`/`UMask` plus required opcode filters into stable names.

- **Risks / sharp edges:**
  - Many TOR/lookup events are only valid with specific filter combinations; the descriptions repeatedly warn that some subevent combinations are invalid.
  - Counter restrictions matter: occupancy events on `Counter: "0"` will fail or mislead if treated like fully general counters.
  - Some events omit `EventCode` (`UNC_C_CLOCKTICKS`, `UNC_H_CLOCKTICKS`), so consumers must understand that these are special/fixed-style definitions.
  - There are documentation inconsistencies/typos in visible text, e.g. mixed `BDX`/`HSX` wording and entries like `UNC_H_IGR_NO_CREDIT_CYCLES.AD_QPI2` whose brief text mentions BL traffic. These are metadata risks even if encodings are correct.
  - Duplicate-like naming patterns (`MISS_*`, `*_OPCODE`, `NID_*`, `LOCAL/REMOTE`) make mis-selection easy without understanding whether the event counts inserts, occupancy, misses, or all references.

- **Study notes:**
  - Read the file as a taxonomy of uncore bottlenecks: cache/TOR pressure (`UNC_C_TOR_*`), ring contention (`UNC_C_RING_*`, `UNC_H_RING_*`), ingress/egress backpressure (`RxR`, `TxR`), HA snoop/directory behavior, and memory-controller credit starvation.
  - The naming convention is meaningful: `MISS_OPCODE` usually means `UMask` selects miss-class TOR entries and `Filter` supplies opcode identity; `NID_*` adds target-node qualification; `*_OCCUPANCY` changes the metric from event count to per-cycle accumulation.
  - `PublicDescription` often contains the real programming contract; it is not just prose. For example, `UNC_C_LLC_LOOKUP.*` explicitly says bit 0 of `UMask` and a state filter are required for meaningful counts.
