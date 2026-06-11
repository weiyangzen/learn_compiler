## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/pipeline.json`
- Purpose: primary Arrow Lake core PMU catalog for pipeline, branch, clock, uop, stall, Topdown, divider, load-block, machine-clear, and retirement events.
- Important symbols/configuration: dense use of `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex/MSRValue`, `Errata`, `Deprecated`, and `Unit`. The same logical event often appears three times for `cpu_core`, `cpu_atom`, and `cpu_lowpower`, sometimes with different encodings or counter availability.
- Dependencies: consumed by perf’s pmu-events loader; hybrid PMU selection depends on `Unit`. Topdown events depend on fixed/general slot counters such as `TOPDOWN.SLOTS`, `TOPDOWN.SLOTS_P`, and matching numerator events. Some events require auxiliary hardware state, e.g. `MISC_RETIRED.LBR_INSERTS` needs LBR enablement, and several `INT_MISC`/`UOPS_RETIRED.MS*` entries program `MSR 0x3F7`.
- Integration role: supplies the event aliases perf exposes for Arrow Lake pipeline analysis, including architectural events (`INST_RETIRED.*`, `CPU_CLK_UNHALTED.*`) and model-specific metrics families (`TOPDOWN_*`, `EXE_ACTIVITY.*`, `BR_MISP_RETIRED.*`).
- Risks: high risk of misunderstanding because identical names map to different encodings by unit; deprecated aliases remain present; errata-tagged low-power events must not be treated as interchangeable with core/atom variants; fixed-counter aliases and programmable-counter aliases coexist under similar names.
- Study notes: read this as three overlapping PMU namespaces. The most structurally important families are `BR_*`, `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `TOPDOWN*`, `UOPS_*`, `LD_BLOCKS.*`, and `MACHINE_CLEARS.*`. Cost-suffixed branch-mispredict events on `cpu_core` are clearly intended for PEBS-style latency analysis even when precision is only described in text.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-cache.json`
- Purpose: Arrow Lake uncore cache/home-agent cache-box TOR allocation events.
- Important symbols/configuration: only two `HAC_CBO` events, `UNC_HAC_CBO_TOR_ALLOCATION.ALL` and `.DRD`, both `PerPkg: 1`, counters `0,1`, event code `0x35`, distinguished by `UMask`.
- Dependencies: relies on an uncore PMU unit named `HAC_CBO`; package-scoped accounting is explicit via `PerPkg`.
- Integration role: gives perf minimal cache-box TOR visibility for package-level traffic allocation analysis.
- Risks: very small surface area; consumers may overgeneralize because only total allocations and coherent data reads are represented.
- Study notes: useful as a contrast with the much richer core PMU files; here the schema is the same, but semantics are package-wide uncore traffic, not per-core execution.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-interconnect.json`
- Purpose: Arrow Lake uncore interconnect / arbitration event definitions for `HAC_ARB`.
- Important symbols/configuration: request-tracker and transaction events such as `UNC_HAC_ARB_REQ_TRK_REQUEST.DRD`, `UNC_HAC_ARB_TRANSACTIONS.{ALL,READS,WRITES}`, and `UNC_HAC_ARB_TRK_REQUESTS.ALL`; all are `PerPkg: 1`.
- Dependencies: assumes perf can bind these events to the `HAC_ARB` PMU; transaction classification is encoded entirely in `UMask`.
- Integration role: package-level visibility into coherent interconnect traffic and request allocation.
- Risks: names distinguish “request tracker” vs “transactions,” so mixing them in analysis would produce misleading ratios; writes explicitly exclude `Mflush`.
- Study notes: this file is narrow but important for uncore bandwidth accounting, especially when paired with `uncore-cache.json` and `uncore-memory.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-memory.json`
- Purpose: Arrow Lake integrated memory-controller and free-running DRAM traffic events.
- Important symbols/configuration: two styles coexist. `imc_free_running_0/1` expose MC0/MC1 free-running counters with fixed counter IDs and `EventCode 0xff`; `iMC` exposes programmable controller events like `UNC_M_CAS_COUNT_{RD,WR}`, `UNC_M_{RD,WR,TOTAL}_DATA`, `ACT/PRE` commands, and experimental thermal states.
- Dependencies: depends on multiple PMU units (`imc_free_running_0`, `imc_free_running_1`, `iMC`) and `PerPkg: 1` package scope. Byte-transfer events are documented as 32-byte chunks, which matters for tooling that converts counts to bytes.
- Integration role: backbone for Arrow Lake DRAM bandwidth and row-command analysis from perf stat/list.
- Risks: free-running counters and programmable IMC counters measure related but not identical things; request counts can exceed actual DRAM commands because of merging; thermal events are explicitly experimental.
- Study notes: separate “request entering controller” from “CAS/ACT/PRE sent to DRAM” and from “data transferred.” That separation is the key modeling concept in this file.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-other.json`
- Purpose: defines a single package-scope uncore clock source.
- Important symbols/configuration: `UNC_CLOCK.SOCKET` on unit `CNCU`, `Counter: FIXED`, `EventCode: 0xff`, `PerPkg: 1`.
- Dependencies: requires a `CNCU` uncore PMU.
- Integration role: denominator/timebase for package-level uncore measurements.
- Risks: fixed uncore clocks are easy to misuse as if they were core cycles; scope is socket/package, not thread/core.
- Study notes: this is a supporting timing primitive for uncore metrics rather than a workload event.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/virtual-memory.json`
- Purpose: Arrow Lake TLB/page-walk catalog covering load, store, and instruction-side translation behavior.
- Important symbols/configuration: major families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB*`, `LD_BLOCKS.DTLB_MISS`, `LD_HEAD.DTLB_MISS*`, `PAGE_WALKER_LOADS.*`, and `TLB_FLUSHES.STLB_ANY`. As in pipeline data, the same event names often differ across `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- Dependencies: perf hybrid PMU selection via `Unit`; page-walk activity metrics depend on counter masks and on model-specific event codes (`0x08/0x49/0x85` for atom/lowpower, `0x11/0x12/0x13` on core).
- Integration role: enables perf to expose VM-translation costs, STLB hit rates, and page-walk size breakdowns for Arrow Lake.
- Risks: same event name can mean different encodings and sampling defaults by unit; some descriptions explicitly include software prefetches or EPT-walk intervals, so counts are not always “demand-only.”
- Study notes: the file is organized by access type first, then by walk phase: miss causing walk, STLB hit, walk active, walk completed by page size, and walk pending.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/cache.json`
- Purpose: Bonnell cache and memory-hierarchy PMU definitions focused on L1D/L2 access classes and retired load hit/miss outcomes.
- Important symbols/configuration: many events encode MESI-state distinctions directly in `EventName` and `UMask`, especially `L2_*` families (`L2_LD`, `L2_IFETCH`, `L2_RQSTS`, `L2_REJECT_BUSQ`, `L2_LOCK`). Counter availability is only `0,1`.
- Dependencies: standard perf pmu-events parsing only; no per-unit hybrid split is present here.
- Integration role: supplies Bonnell-specific cache event names that perf can surface without deriving them from architectural events.
- Risks: very granular MESI/demand/prefetch naming can invite double counting if multiple variants are combined; `MEM_LOAD_RETIRED.L2_HIT/MISS` are semantically different from request-side `L2_*` events.
- Study notes: the file mixes request-side, line-in/line-out, bus-busy, and retired-load views of the hierarchy. Treat those as separate measurement layers.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/counter.json`
- Purpose: declares Bonnell PMU counter inventory.
- Important symbols/configuration: `Unit: core`, `CountersNumFixed: 4`, `CountersNumGeneric: 2`.
- Dependencies: used by perf metadata handling rather than event selection logic.
- Integration role: informs tooling about architectural capacity limits for this PMU description set.
- Risks: this is purely capability metadata; it does not describe encodings, so it must be interpreted alongside the event JSON files.
- Study notes: useful anchor for understanding why all Bonnell event files consistently use only counters `0,1` plus fixed counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/floating-point.json`
- Purpose: Bonnell floating-point and SIMD event catalog.
- Important symbols/configuration: x87, FP assist, SIMD assist, retired SIMD instruction classes, saturated arithmetic, and SIMD/x87 uop execution families. A recurring suffix split appears: `.S` for executed/speculative counts and `.AR` for retired/at-retirement variants. Some entries carry `PEBS`.
- Dependencies: depends on perf recognizing PEBS-capable events where `PEBS` is present; otherwise standard event-code/umask parsing.
- Integration role: makes Bonnell’s FP/SIMD-specific performance counters visible to perf with semantic names rather than raw encodings.
- Risks: `.S` vs `.AR` naming is easy to misread; execution and retirement events are not interchangeable. Some families count instructions, others micro-ops, and others assists.
- Study notes: the consistent taxonomy is the main value here: assists, retired instruction classes, executed uops, retired uops, and x87 computational ops.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/frontend.json`
- Purpose: Bonnell front-end PMU definitions for fetch, icache, decode, and micro-sequencer activity.
- Important symbols/configuration: `BACLEARS.ANY`, `ICACHE.{ACCESSES,HIT,MISSES}`, `DECODE_STALL.*`, `MACRO_INSTS.*`, and `UOPS.MS_CYCLES`. All are limited to the two generic counters.
- Dependencies: standard perf event parsing only.
- Integration role: provides the Bonnell front-end stall and fetch observability needed for pipeline diagnosis.
- Risks: some event families measure cycles, others instructions, others decoded macro-instructions or MS-issued uops; mixing them without normalization is error-prone.
- Study notes: small file, but it covers the main Bonnell front-end states: fetch quality, decode backpressure, and microcode-sequencer use.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/memory.json`
- Purpose: Bonnell memory-side events for misalignment/split accesses and software/hardware prefetch activity.
- Important symbols/configuration: `MISALIGN_MEM_REF.*` contains both bubble-cycle and split-access variants, with `.AR` forms for retirement-based counts. `PREFETCH.*` distinguishes hardware prefetch, individual software prefetch opcodes, and grouped L2/software-prefetch classes.
- Dependencies: standard perf parsing; no special PMU unit metadata.
- Integration role: complements cache and pipeline files by exposing alignment penalties and prefetch instruction/request behavior.
- Risks: split/bubble events are subtle and combine alignment and segment-base effects in the descriptions; software-prefetch events mix executed vs retired variants.
- Study notes: if studying latency pathologies on Bonnell, pair these with `cache.json` and `virtual-memory.json`, since this file alone does not show downstream cache/TLB outcomes.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/other.json`
- Purpose: miscellaneous Bonnell PMU events covering bus traffic, snoops, interrupts, EIST, thermal trips, and segment loads.
- Important symbols/configuration: large `BUS_*` family distinguishes `ALL_AGENTS` vs `SELF` via naming and `UMask`; also includes `EXT_SNOOP.*`, `CYCLES_INT_MASKED.*`, `EIST_TRANS`, `HW_INT_RCV`, `SEGMENT_REG_LOADS.ANY`, and `THERMAL_TRIP`.
- Dependencies: standard perf parsing; semantics are platform/bus-specific rather than architectural.
- Integration role: fills out non-core-execution observability for Bonnell, especially external bus behavior.
- Risks: these events are highly platform-specific and many counts are bus-cycle durations rather than discrete transactions; `ALL_AGENTS` and `SELF` variants should not be compared naively.
- Study notes: this is the least “pipeline-like” Bonnell file and the most board/platform-sensitive. It is best read as system-observability metadata.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/pipeline.json`
- Purpose: Bonnell execution-pipeline PMU catalog for branches, clocks, arithmetic ops, reissue, store forwarding, retirement, and machine clears.
- Important symbols/configuration: central families are `BR_*`, `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `DIV/MUL.*`, `REISSUE.*`, `STORE_FORWARDS.*`, and `UOPS_RETIRED.*`. Fixed counters are explicitly used for instructions and clock events; some precise events advertise `PEBS`.
- Dependencies: perf must distinguish fixed-counter events from programmable ones; PEBS support matters for `BR_INST_RETIRED.MISPRED` and `INST_RETIRED.ANY_P`.
- Integration role: main Bonnell source for core execution analysis and basic CPI/branch behavior studies.
- Risks: naming is older and less uniform than Arrow Lake; some pairs such as `UOPS_RETIRED.ANY`, `.STALLED_CYCLES`, and `.STALLS` share the same visible encoding fields in the excerpt, so consumers must rely on perf’s higher-level event semantics rather than assuming unique raw forms here.
- Study notes: this file is the Bonnell analog of Arrow Lake’s `pipeline.json`, but much smaller and less layered. Start with clock, instruction, branch, and reissue families.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/virtual-memory.json`
- Purpose: Bonnell virtual-memory and translation event definitions for DTLB/ITLB misses and page walks.
- Important symbols/configuration: `DATA_TLB_MISSES.*`, `ITLB.*`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `PAGE_WALKS.*`. Several events expose both duration (`*_CYCLES`) and count (`*_WALKS`) forms.
- Dependencies: some events are PEBS-capable (`ITLB.MISSES`, `MEM_LOAD_RETIRED.DTLB_MISS`); otherwise standard counter programming.
- Integration role: gives perf Bonnell-specific visibility into translation failures and page-walk overhead.
- Risks: DTLB events distinguish generic miss, load miss, store miss, and L0 DTLB miss; those are related but not interchangeable. Duration and count events need careful ratioing.
- Study notes: unlike Arrow Lake’s richer split by page size and walk phase, Bonnell’s VM file is compact and centered on miss classes plus total page-walk cost.
