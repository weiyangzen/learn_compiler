# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-io.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-io.json`
- Purpose: declarative PMU event table for Sierra Forest uncore IIO (`Unit: "IIO"`), exposing PCIe/IOMMU/request-queue telemetry to `perf` through named aliases and raw encodings.
- Important symbols/configuration: event families are `UNC_IIO_CLOCKTICKS`, completion-buffer insert/occupancy (`0xC2`, `0xD5`), CPU-to-device and device-to-CPU data/transaction traffic (`0xC0`, `0x83`, `0xC1`, `0x84`), IOMMU events (`0x40`..`0x43`), outstanding-request occupancy (`0x88`, `0xC5`), and target classification (`0x8e`). Common selectors are `EventCode`, `UMask`, `PortMask`, `FCMask`, `Counter`, `PerPkg`.
- Dependencies: relies on perf’s JSON PMU schema and on the IIO PMU supporting extra qualifiers such as `PortMask` and `FCMask`; some events also depend on alias/deprecation handling (`UNC_IIO_NUM_OUSTANDING_REQ_FROM_CPU.TO_IO` vs deprecated misspelled alias).
- Integration role: maps hardware register encodings into user-facing names, often with `ALL_PARTS` plus per-port `PART0`..`PART7` variants, so higher-level perf tooling can aggregate or isolate individual IIO partitions.
- Risks: heavy repetition makes copy/paste drift likely; there is already a spelling inconsistency in deprecated `UNC_IIO_NUM_OUSTANDING_REQ_FROM_CPU.TO_IO`; some families mix `Experimental` coverage inconsistently; port mask literals vary in width (`0x02` vs `0x002`), which is harmless for JSON strings but can complicate audits.
- Study notes: distinguish direction carefully: `REQ_BY_CPU` means CPU-initiated traffic to cards/MMIO, `REQ_OF_CPU` means card-originated traffic toward CPU/DRAM; occupancy-style events are limited to counters `2,3` or `0,1` depending on hardware support, which matters when composing event groups.
