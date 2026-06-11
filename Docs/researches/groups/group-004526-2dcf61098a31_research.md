## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/frontend.json`
Purpose: Skylake-X front-end PMU event catalog for `perf`, focused on fetch/decode delivery, front-end cache/TLB misses, DSB/MITE/MS path usage, and front-end starvation after retirement.

- Important symbols/configuration:
  - Core schema is event records with `EventName`, `EventCode`, `UMask`, `Counter`, and optional modifiers like `CounterMask`, `PEBS`, `MSRIndex`/`MSRValue`, `Invert`, `EdgeDetect`, `AnyThread`.
  - `FRONTEND_RETIRED.*` is the densest family: same base `EventCode` `0xC6` plus MSR programming in `0x3F7` to distinguish DSB/iTLB/L1I/L2/STLB misses and latency thresholds (`LATENCY_GE_*`, bubble filters).
  - `IDQ.*` splits delivery sources among DSB, MITE, and microcode sequencer, with aliases such as `IDQ.ALL_DSB_CYCLES_4_UOPS` == `IDQ.DSB_CYCLES_OK`.
  - `ICACHE_*`, `BACLEARS.ANY`, `DECODE.LCP`/`ILD_STALL.LCP`, and `DSB2MITE_SWITCHES.*` describe fetch/tag/decode-path penalties.
- Dependencies:
  - Depends on Intel PMU encoding semantics visible in the fields: programmable counters `0,1,2,3`, PEBS support, and model-specific MSR filters.
  - Alias pairs require downstream tooling to preserve equivalent encodings without double-counting conceptual events.
- Integration role:
  - Provides the model-specific front-end event namespace that `perf` can expose for Skylake-X, especially for top-down diagnosis of fetch bandwidth, fetch latency, DSB miss, and decode path switching.
  - The many latency bucket variants are likely building blocks for higher-level metrics/grouping elsewhere in the same PMU data tree.
- Risks:
  - Heavy reuse of `EventCode 0x79` and `0xC6` means a wrong `UMask`, `CounterMask`, or `MSRValue` silently changes semantics.
  - Alias entries can drift in documentation or metadata even when encoding matches.
  - `PEBS` differs across near-identical events (`LATENCY_GE_1` uses `PEBS: 2`, most others `1`), which matters for sampling precision.
- Study notes:
  - Read this file as three clusters: fetch/decode penalties, instruction-cache/TLB miss attribution, and IDQ source accounting.
  - The `FRONTEND_RETIRED.LATENCY_GE_*` family is thresholded; compare thresholds and bubble qualifiers rather than treating them as unrelated events.
  - The DSB/MITE/MS names encode pipeline provenance directly and are useful for mapping front-end bottlenecks to architectural structures.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/memory.json`
Purpose: Skylake-X memory/offcore/transactional-memory PMU catalog covering L3-miss activity, offcore response classification, demand-load latency sampling, machine clears from memory ordering, and TSX/HLE/RTM behavior.

- Important symbols/configuration:
  - `CYCLE_ACTIVITY.*` supplies outstanding-miss and stall views for L3 misses.
  - `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` uses `EventCode 0xcd`, `Data_LA: 1`, and `MSRIndex 0x3F6` with threshold-selecting `MSRValue`; these are latency-sampling events, not simple counts.
  - `OFFCORE_REQUESTS*` records queue occupancy/request counts for L3-miss demand reads.
  - `OFFCORE_RESPONSE.*` is the dominant family: same base event codes `0xB7, 0xBB` plus `MSRIndex 0x1a6,0x1a7` and large `MSRValue` bitmasks that classify request type, miss level, snoop result, and DRAM locality.
  - `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.MISC*`, and `TX_MEM.*` cover transactional execution lifecycle and abort causes.
  - `MACHINE_CLEARS.MEMORY_ORDERING` carries explicit errata marker `SKL089`.
- Dependencies:
  - Strong dependency on model-specific offcore response MSR programming; correct semantics require both event select and paired response-mask MSRs.
  - TSX/HLE/RTM events depend on processor transactional-memory support and on precise interpretation of abort categories.
- Integration role:
  - Supplies perf’s low-level vocabulary for memory-bound/top-down analysis, especially remote-vs-local DRAM, remote cache forwarding/HITM, and demand-vs-prefetch breakdowns.
  - Enables profiling of transactional-memory pathologies alongside ordinary memory latency issues in the same PMU dataset.
- Risks:
  - The `OFFCORE_RESPONSE.*` table is highly repetitive and mask-heavy; copy/paste errors in `MSRValue` would be hard to spot and could mislabel locality or request type.
  - Similar names differ only by one axis (`ALL` vs `DEMAND`, `PF_L2` vs `PF_L3`, `REMOTE_HITM` vs `REMOTE_HIT_FORWARD`), so downstream use is error-prone without careful filtering.
  - `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` reports sampled long-latency loads, not exhaustive latency histograms.
- Study notes:
  - The offcore naming scheme is systematic: `request-class.miss-level.response-source`.
  - The file has two conceptual halves: memory hierarchy/offcore traffic, then TSX/HLE/RTM.
  - For ABI/tooling relevance, `MSRIndex`/`MSRValue` fields here are the most critical data, because they carry the actual offcore-response selector encoding.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/metricgroups.json`
Purpose: name-to-description map for metric group labels used by Skylake-X `perf` metrics, especially Intel top-down analysis categories and issue-focused groupings.

- Important symbols/configuration:
  - Keys are group identifiers such as `TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`, and many semantic buckets like `Frontend`, `MemoryBound`, `DSB`, `MachineClears`, `Prefetches`, `MemOffcore`.
  - Most values are short provenance strings, often “Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet.”
  - `tma_issue*` keys document issue-centric metric relationships rather than direct PMU events.
- Dependencies:
  - This file does not define metrics or events itself; it depends on external metric definitions using these group names consistently.
  - Naming conventions visibly mirror Intel TMA terminology (`tma_*`, `TopdownL*`).
- Integration role:
  - Acts as metadata for organizing or presenting derived metrics in `perf`, likely for filtering, display grouping, or documentation rather than hardware programming.
  - Bridges raw event definitions and higher-level analysis categories.
- Risks:
  - Pure string metadata means no hardware breakage, but name drift would fragment grouping behavior across tooling if metric definitions reference mismatched keys.
  - Duplicate conceptual groups exist in different naming styles (`MemoryBW` and `Memory_BW`, `MachineClears` and `Machine_Clears`), which suggests compatibility burden.
- Study notes:
  - Treat this as a controlled vocabulary, not executable logic.
  - The presence of both `TopdownL*` and `tma_L*_group` suggests multiple naming eras or consumers that must be kept in sync.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/other.json`
Purpose: small catch-all PMU table for Skylake-X power-license, interrupt, and memory-disambiguation reset events that do not fit the larger front-end/memory/pipeline buckets.

- Important symbols/configuration:
  - `CORE_POWER.LVL0_TURBO_LICENSE`, `.LVL1_TURBO_LICENSE`, `.LVL2_TURBO_LICENSE`, and `.THROTTLE` all share `EventCode 0x28` with different `UMask` values to describe AVX-related turbo license levels and throttling.
  - `HW_INTERRUPTS.RECEIVED` is a simple interrupt-count event on `EventCode 0xCB`.
  - `MEMORY_DISAMBIGUATION.HISTORY_RESET` is a single event on `EventCode 0x09`.
- Dependencies:
  - Depends on Skylake-X PMU support for the power-license event semantics; names imply tight coupling to AVX turbo behavior.
- Integration role:
  - Provides supplementary observability for power/frequency clipping and external interrupt activity that can explain performance anomalies not attributable to front-end or back-end structure stalls.
- Risks:
  - Very small file, but event interpretation risk is high: “turbo license” counters indicate power-delivery class residency, not instruction counts.
  - Lack of surrounding context in this file means consumers must avoid overinterpreting these as direct workload mix metrics.
- Study notes:
  - This is the repository’s miscellaneous bucket for this model.
  - The `CORE_POWER.*` family is especially relevant when correlating AVX-512-heavy code with frequency behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/pipeline.json`
Purpose: broad Skylake-X execution-pipeline PMU catalog spanning retired instructions/branches, speculation recovery, cycle activity, execution-port utilization, allocator/RS/uop flow, machine clears, LSD, and stall/resource events.

- Important symbols/configuration:
  - Branch families: `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, `BR_MISP_RETIRED.*`; several carry errata `SKL091` and PEBS/non-PEBS variants.
  - Clock/instruction baselines: `CPU_CLK_UNHALTED.*`, `CPU_CLK_THREAD_UNHALTED.*`, `INST_RETIRED.*`; some use fixed counters (`Fixed counter 0/1/2`), others programmable counters.
  - Stall/activity families: `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `INT_MISC.*`, `RS_EVENTS.*`.
  - Uop flow families: `UOPS_ISSUED.*`, `UOPS_EXECUTED.*`, `UOPS_RETIRED.*`, plus port-specific dispatch with `UOPS_DISPATCHED_PORT.PORT_0`..`PORT_7`.
  - Front-end-adjacent execution data appears here too: `ILD_STALL.LCP`, `INST_DECODED.DECODERS`, `LSD.*`.
  - Common modifiers include `CounterMask`, `Invert`, `EdgeDetect`, `AnyThread`, `PEBS`, and errata tags `SKL091`, `SKL044`.
- Dependencies:
  - Depends on architectural fixed counters as well as model-specific programmable encodings.
  - Precise sampling variants rely on PEBS; some events constrain usable counters (`INST_RETIRED.PREC_DIST` on counter `1`, `INST_RETIRED.TOTAL_CYCLES_PS` on `0,2,3`).
- Integration role:
  - This is the core execution-side event table for `perf` on Skylake-X, supplying the raw counters needed for CPI, branch behavior, execution utilization, top-down back-end analysis, and issue/retire throughput studies.
  - It complements `frontend.json` and `memory.json` by covering the shared pipeline and retirement machinery.
- Risks:
  - Similar names hide important differences: `THREAD` vs `THREAD_P`, fixed vs programmable counters, precise vs non-precise retired-branch forms.
  - Errata markers matter operationally; events like retired branches/instructions may require caution in analysis.
  - Multiple “stall cycles” events use `Invert` plus `CounterMask`, so consumers must understand perf’s event qualification semantics, not just the event name.
- Study notes:
  - Read the file in layers: architectural baselines, branch/speculation events, memory-related cycle activity, then uop lifecycle from issue to execute to retire.
  - The port-dispatch block provides a direct map from PMU names to execution ports, useful for port-pressure studies.
  - `LSD.*`, `RS_EVENTS.EMPTY_*`, and `INT_MISC.RECOVERY_CYCLES` are valuable for separating front-end starvation from bad speculation and back-end underutilization.
