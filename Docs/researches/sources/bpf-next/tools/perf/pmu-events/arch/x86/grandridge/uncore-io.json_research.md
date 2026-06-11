# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-io.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-io.json`
- Purpose: Grand Ridge integrated I/O (`IIO`) PMU table for PCIe/completion-buffer activity, CPU-to-device and device-to-CPU data/transaction flows, IOMMU behavior, request target classification, and page-walk tracker occupancy.
- Important symbols/config: `PortMask` splits events by `PART0`..`PART7` and `ALL_PARTS`; `FCMask` appears on many IIO events and likely participates in request-class filtering; some occupancy/data events only allow `Counter: "0,1"` or `Counter: "2,3"`, which matters for multiplexing.
- Dependencies/integration: Depends on perf supporting IIO-specific selector fields such as `PortMask` and `FCMask`. Integrates as the PCIe/IOMMU observability layer complementary to cache and memory-controller files.
- Risks/study notes: This file is especially copy/paste-prone because many events differ only by part bit. Some `BriefDescription` values are just `"-"`, so the event name and masks carry most of the semantics. Counter-subset restrictions are easy to miss and can cause scheduling conflicts or confusing “cannot be scheduled” behavior.
