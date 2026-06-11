# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-io.json

Source group: `group-004482-84dbd1df6d41`
Grouped report: `Docs/researches/groups/group-004482-84dbd1df6d41_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-io.json`

This JSON is a perf PMU event table for Emerald Rapids x86 uncore I/O blocks. It declaratively maps human-facing `EventName`s to hardware encodings and scope metadata so `tools/perf/pmu-events` can expose IIO and M2PCIe counters without hardcoding the catalog in C. The file is heavily data-driven: each object binds an `EventCode` plus qualifiers such as `UMask`, `PortMask`, `FCMask`, `Counter`, `Unit`, and `PerPkg`, with optional `BriefDescription`, `PublicDescription`, and `Experimental`.

Important visible symbol families:
- `UNC_IIO_*` covers integrated I/O activity under `Unit: "IIO"` and `Unit: "iio_free_running"`, including clockticks, bandwidth freerun counters, completion buffer inserts/occupancy, CPU-to-device and device-to-CPU data/transaction requests, arbitration request/request-won stages, IOMMU/IOTLB/page-walk behavior, mask-match debug events, outbound request issue, and PCIe request pipeline completion stages.
- `UNC_M2P_*` covers `Unit: "M2PCIe"` and models the memory-to-PCIe path: clockticks, ordering stalls, IIO credit acquire/reject/in-use, local/remote/shared/dedicated P2P credit accounting, ingress/egress queue fullness/not-empty/inserts, and Tx/Rx credit events.
- Encodings are partitioned by `PART0`..`PART7`, `ALL_PARTS`, `ALL`, or per-agent/per-link/per-port suffixes, with `PortMask` selecting lane/slot/link targets and `Counter` constraining which hardware counters can measure each event.

Dependencies and integration role are implicit in schema shape. This file depends on perf’s pmu-events JSON ingestion expecting these keys and on platform support for Emerald Rapids uncore units named here (`IIO`, `M2PCIe`, `iio_free_running`). `PerPkg: "1"` indicates package-scoped aggregation; `Experimental: "1"` flags events that userland or tooling may treat less confidently. Repeated use of `EventCode` with different `UMask`/`PortMask` combinations shows the file is essentially the ABI description for deriving many named perf events from a smaller set of hardware registers.

Risks and quality notes visible in the data:
- There are several description inconsistencies and likely copy-paste artifacts, especially in `PublicDescription` text for `PART4`-`PART7` variants and some occupancy entries where slot/lane wording does not track the suffix cleanly.
- Some names/descriptions appear mismatched, e.g. `UNC_IIO_IOMMU1.PWC_1G_HITS` described as “2M”, `PWC_2M_HITS` described as “4K”, `PWC_512G_HITS` described as “1G”; these may confuse documentation consumers even if encodings are correct.
- `Counter` constraints vary significantly (`0`, `0,1`, `2,3`, `0,1,2,3`, `1`..`8` for freerun), so any tooling that schedules multiple events must respect counter availability or risk multiplexing/failures.
- `PortMask` semantics are domain-specific and not self-validating; wrong mask-to-slot interpretation would silently produce misleading measurements.
- The file is large and repetitive, so manual maintenance is error-prone; the repeated patterns suggest it may benefit from generation from a higher-level source, but no generator is visible here.

Study notes:
- Read this as a schema instance, not executable logic: the key engineering task is understanding how perf converts these rows into event aliases and filter strings.
- Start by grouping on `Unit` and `EventCode`; that reveals the main hardware subdomains faster than reading linearly.
- For correctness review, compare repeated `PARTn` series for monotonic `PortMask` progression and stable `UMask` semantics within a family.
- The most ABI-relevant fields here are `EventName`, `EventCode`, `UMask`, `PortMask`, `FCMask`, `Counter`, and `Unit`; descriptions help humans but do not define measurement behavior by themselves.
