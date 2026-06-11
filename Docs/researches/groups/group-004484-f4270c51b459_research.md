## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/pipeline.json`
Defines Goldmont core pipeline/perf events: retired branches and mispredicts, clocks, retire/uop throughput, issue-slot underfill, load blocking, machine clears, and divider activity. Important fields are `EventCode`, `UMask`, `Counter`, fixed-counter aliases (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`), and `PEBS` on branch/load/uop events; it integrates as the main core event catalog for Goldmont, with risks around same-code/many-UMask families, fixed-vs-programmable semantic differences, and PEBS contention noted in descriptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/virtual-memory.json`
Covers Goldmont translation and page-walk events: `ITLB.MISS`, `MEM_UOPS_RETIRED.DTLB_MISS*`, and `PAGE_WALKS.*` cycle counters. `Data_LA` and `PEBS` make the `MEM_UOPS_RETIRED.*` entries special, and the file complements `pipeline.json`’s generic memory-uop family; study carefully that `PAGE_WALKS.*` are duration-style cycle events, while DTLB-miss retire events can coalesce multiple accesses to the same page.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/cache.json`
Defines Goldmont Plus cache/memory hierarchy events, from L1/L2 hit/miss retire events and `LONGEST_LAT_CACHE.*` to a very large `OFFCORE_RESPONSE` matrix keyed by `MSRIndex`/`MSRValue`. Dependencies are explicit on PEBS/Data LA for retired loads and on offcore MSR programming for `0xB7` events; biggest risks are configuration complexity, the many near-duplicate request/response variants, and the fact that `OUTSTANDING` subsets are only exposed on one MSR index in several cases.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/counter.json`
This is the counter-capability descriptor for Goldmont Plus core PMUs: `Unit: core`, `CountersNumFixed: 3`, `CountersNumGeneric: 4`. It provides the capacity context that the other Goldmont Plus event files assume; there is little logic here, but any mismatch between these limits and per-event `Counter` fields would be an integration risk.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/floating-point.json`
Small FP-focused extension: FP divider busy cycles, FP-assist machine clears, and retired FP divide uops. It depends on the broader pipeline families (`CYCLES_DIV_BUSY.*`, `MACHINE_CLEARS.*`, `UOPS_RETIRED.*`) and is useful because it separates busy-time, assist-pathology, and retire counts; note the lower `SampleAfterValue` on `MACHINE_CLEARS.FP_ASSIST`, which suggests intentionally different sampling cadence.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/frontend.json`
Front-end definitions for Goldmont Plus: `BACLEARS.*`, wrong-predecode restrictions, `ICACHE.*`, and `MS_DECODED.MS_ENTRY`. These events integrate with fetch-stall and uop-delivery analysis from adjacent files; key study note is that the I-cache events explicitly say they count differently than Silvermont, so cross-microarchitecture comparisons are risky.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/memory.json`
Adds a narrow memory-specific set: `MACHINE_CLEARS.MEMORY_ORDERING` plus load/store page-split retire events under `MISALIGN_MEM_REF.*`. It complements `pipeline.json` machine-clear events and `virtual-memory.json` page-walk events; the main risk is misreading these as generic misalignment counters when they specifically describe retired page-boundary splits.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/other.json`
Miscellaneous Goldmont Plus events for fetch stalls and hardware interrupts: `FETCH_STALL.ALL`, ITLB-pending fetch stalls, and `HW_INTERRUPTS.*`. These integrate with frontend and VM files for latency diagnosis; study note is that the fetch-stall events count stalled cycles, not misses, while interrupt-mask events are strongly workload/OS dependent.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/pipeline.json`
Goldmont Plus pipeline catalog largely mirrors Goldmont but adds `INST_RETIRED.PREC_DIST` and `MACHINE_CLEARS.PAGE_FAULT`, and keeps the main branch/uop/issue/load-block families. It is the central event file for top-level core analysis on this microarchitecture; notable visible risks are inconsistent-looking metadata such as `PEBS: "2"` on fixed `INST_RETIRED.ANY` despite text saying PEBS records are unavailable, plus several `MACHINE_CLEARS.*` sample values that differ from nearby families.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/virtual-memory.json`
A richer VM/TLB breakdown than Goldmont: load/store/ITLB walks by page size, `*_WALK_PENDING`, `EPT.WALK_PENDING`, `ITLB.MISS`, `MEM_UOPS_RETIRED.DTLB_MISS*`, and `TLB_FLUSHES.STLB_ANY`. It integrates with pipeline/cache events for diagnosing translation overhead and virtualization effects; the main study point is to distinguish completed-walk counters from pending-cycle counters and to aggregate page-size-specific counters deliberately.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/cache.json`
Grand Ridge cache file is much broader: L1/L2 fills/evictions, `L2_REQUEST.*`, `LONGEST_LAT_CACHE.*`, stall attribution (`MEM_BOUND_STALLS_*`), memory retire hit/miss families, scheduler blocks, PEBS-tagged load-latency thresholds via `MSRIndex 0x3F6`, and `OCR.*` offcore-response events. It is tightly coupled to `grr-metrics.json`; main risks are architecture-specific semantics under reused names, mixed counter eligibility (`LOAD_LATENCY_GT_*` only on counters `0,1`), and heavy dependence on auxiliary MSR programming.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/counter.json`
Describes PMU capacity for both core and uncore units on Grand Ridge: `core` has 3 fixed/8 generic, while `B2CMI`, `CHA`, `IMC`, `IIO`, `IRP`, `PCU`, and `CHACMS` expose 4 generic counters each. This file underpins the metric file’s uncore formulas; a visible maintenance risk is heterogeneous JSON typing, since `PCU.CountersNumGeneric` is numeric `4` while most others are strings.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/floating-point.json`
Defines Grand Ridge FP arithmetic counters: divider-active cycles, FP flops retired, width/precision-specific retired FP instructions, FP-assist clears, and FP divide uops. It feeds directly into the `Flops` metrics in `grr-metrics.json`; the main risk is mixing incompatible units in analysis, because some events count operations, others count instructions, and others count uops, with deprecated aliases (`SP`/`DP`) still present.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/frontend.json`
Frontend-specific Grand Ridge events are compact: `BACLEARS.ANY`, `FRONTEND_RETIRED.ITLB_MISS`, `ICACHE.ACCESSES`, `ICACHE.MISSES`, and `MS_DECODED.MS_BUSY`. These support the topdown/frontend metrics and complement the broader `TOPDOWN_FE_BOUND.*` definitions in `pipeline.json`; key study note is that `FRONTEND_RETIRED.ITLB_MISS` is a retired-tagged symptom signal, not just a raw frontend miss counter.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/grr-metrics.json`
This is the derived-metric layer for Grand Ridge: power residency, CPI/IPC/frequency, TLB/cache miss-per-instruction ratios, IO and memory bandwidth, SMI, and extensive topdown/TMA formulas. It depends on many events from the other Grand Ridge JSONs plus uncore/MSR pseudo-sources like `msr@tsc@`, `duration_time`, `#SYSTEM_TSC_FREQ`, and several event names not visible in this subset, so the main risk is broken formulas if referenced symbols or aliases drift; also note the fixed `6 * CPU_CLK_UNHALTED.CORE` denominator baked into many topdown metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/memory.json`
Defines Grand Ridge memory-retirement stall decomposition via `LD_HEAD.*`, memory-ordering clears, page-split events, and `OCR.*.L3_MISS` variants. It complements the cache file’s `OCR.*.ANY_RESPONSE`/hit events and is heavily consumed by `grr-metrics.json`; study carefully that `LD_HEAD.*` are stall-cycle attribution events at retirement, not counts of loads.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/metricgroups.json`
A pure metadata map from group name to human description for `Flops`, `Ifetch`, `Load_Store_Miss`, power/summary groups, and the TMA hierarchy/helper groups. Its only job is organizing `grr-metrics.json`; the main risk is naming drift, especially because both human-facing groups and helper groups coexist and one key (`load_store_bound`) uses a different naming style.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/other.json`
Very small miscellaneous file: a deprecated `LBR_INSERTS.ANY` alias and `OCR.STREAMING_WR.ANY_RESPONSE`. It integrates with `pipeline.json`’s `MISC_RETIRED.LBR_INSERTS` alias and the broader OCR namespace; risk is mostly duplicate naming plus the offcore event’s dependence on correct MSR configuration.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/pipeline.json`
This is the main Grand Ridge core-event catalog: branch retire/mispredict families, clock/instruction aliases, load-blocks, machine clears, misc-retired events, serialization, full topdown FE/BE/bad-spec/retiring families, and retired uop subtypes. It is the backbone for `grr-metrics.json` and shares names with other architectures while changing taxonomy (`NEAR_CALL`, `INDIRECT`, `THREAD` aliases, explicit topdown slot events), so the main risks are alias/deprecation churn, same-code/different-UMask ambiguity, and misinterpreting these slot-based counters without the accompanying metric formulas.
