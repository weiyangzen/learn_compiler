## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/pipeline.json`
Purpose: Cortex-A75 pipeline-stall/event catalog. Key symbols are standard `STALL_FRONTEND`/`STALL_BACKEND` plus raw-coded microarchitectural events `LF_STALL` (`0xC0`), `PTW_STALL` (`0xC1`), `D_LSU_SLOT_FULL` (`0xD3`), `LS_IQ_FULL` (`0xD8`), `DP_IQ_FULL` (`0xD9`), and `DE_IQ_FULL` (`0xDA`). Integration is via perf PMU-event ingestion, with this file mixing `ArchStdEvent` aliases and implementation-specific `EventCode`s; study risk is that vendor wording includes typos (`despatch`, `accpt_instr`) and the queue-full counters are cycle-style occupancy signals, not operation counts.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/branch.json`
Purpose: minimal Cortex-A76 branch predictor event list. It exposes `BR_MIS_PRED` and `BR_PRED`, both via `ArchStdEvent`, with local descriptions clarifying speculative branch misprediction vs total predicted branches. Integration depends entirely on shared architectural event definitions; risk is low local detail and no raw encodings.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/bus.json`
Purpose: A76 core/bus activity aliases. Important entries are `CPU_CYCLES`, `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, and `BUS_ACCESS_WR`, with `BUS_CYCLES` explicitly documented as duplicating `CPU_CYCLES`. Integration role is standard counter exposure for perf bandwidth/traffic views; study note is that beat-count semantics for `BUS_ACCESS*` matter, and two entries have no local descriptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/cache.json`
Purpose: broad A76 cache and TLB event map spanning L1/L2/L3, LL cache, and table walks. Important symbols include high-level refill/access/writeback events plus finer-grain read/write/inner/outer/victim/clean/invalidation variants such as `L1D_CACHE_REFILL_INNER`, `L2D_CACHE_WB_VICTIM`, and `DTLB_WALK`. Integration is as a dense standard-event alias set for perf cache metrics; risk is uneven metadata quality because the first half is documented while many trailing entries are name-only, so semantic precision depends on external architectural definitions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/exception.json`
Purpose: A76 exception and fault event taxonomy. It covers taken exceptions, trap-not-local variants, and `MEMORY_ERROR`, with the latter explicitly described as ECC/parity faults in protected core RAMs. Integration is straightforward into perf exception-event lookup; risk is mostly that most entries are bare aliases with no local disambiguation beyond their names.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/instruction.json`
Purpose: A76 instruction-side event catalog mixing retired and speculative operation classes. Key symbols include `INST_RETIRED`, `INST_SPEC`, `BR_RETIRED`, `BR_MIS_PRED_RETIRED`, barriers (`ISB_SPEC`/`DSB_SPEC`/`DMB_SPEC`), loads/stores, exclusives, crypto, SIMD/FP, and PC-changing branches. Integration role is to back operation-mix and branch metrics; study risk is that retired and speculative counters live together, so consumers must not compare them without intent.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/memory.json`
Purpose: A76 memory-access and alignment event aliases. Important entries are aggregate/read/write `MEM_ACCESS*`, `REMOTE_ACCESS`, and speculative unaligned access counters `UNALIGNED_LD_SPEC`, `UNALIGNED_ST_SPEC`, and `UNALIGNED_LDST_SPEC`. Integration is as a small standard-memory event set; risk is sparse local documentation for most fields.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/pipeline.json`
Purpose: top-level A76 pipeline stall aliases. `STALL_FRONTEND` and `STALL_BACKEND` are locally described in cycle terms: no fetched instructions to dispatch vs resource-constrained dispatch blockage. Integration is direct support for cycle-accounting metrics; study note is that both are cycle counters, not slot counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/branch.json`
Purpose: A77 branch-event alias file. It exposes `BR_MIS_PRED`, `BR_PRED`, `BR_IMMED_SPEC`, `BR_RETURN_SPEC`, and `BR_INDIRECT_SPEC`, broadening beyond A76 to specific speculative branch classes. Integration depends on standard event-name resolution; risk is zero local description text.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/bus.json`
Purpose: A77 bus/core cycle and transfer aliases. It defines `CPU_CYCLES`, `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, and `BUS_ACCESS_WR` with no local commentary. Integration is simple perf event exposure; study risk is that duplicate/beat semantics are implicit rather than explained here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/cache.json`
Purpose: A77 cache/TLB/LL-cache event inventory. It includes the same broad hierarchy as A76, from `L1I_CACHE_REFILL` through `L3D_CACHE_RD`, with per-access and refill subvariants. Integration role is to populate perf’s cache event namespace for this CPU; risk is complete dependence on architectural names because this file contains no descriptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/exception.json`
Purpose: A77 exception event aliases. It covers visible exceptions, memory error, and trap variants through `EXC_TRAP_FIQ`. Integration is standard perf exception mapping; study note is that semantics must be learned from shared architecture docs, not this file.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/instruction.json`
Purpose: A77 instruction/operation class aliases. Important groups are retired control-flow events, exclusives, load/store, integer DP, SIMD/FP, crypto, barriers, and release/acquire operations. Integration is the instruction-side source for perf operation-mix reporting; risk is no local descriptions and no explicit `OP_*` micro-op counters yet.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/memory.json`
Purpose: A77 memory and unaligned-access alias set. It mirrors A76 with `MEM_ACCESS*`, `REMOTE_ACCESS`, and speculative unaligned counters. Integration is direct and low-complexity; risk is bare naming only.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/pipeline.json`
Purpose: minimal A77 pipeline stall file. It carries only `STALL_FRONTEND` and `STALL_BACKEND`. Integration is simple cycle-accounting support; study note is that there are no slot-level or memory-bound refinements here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/branch.json`
Purpose: A78 branch-event alias file. It matches A77’s set: `BR_MIS_PRED`, `BR_PRED`, `BR_IMMED_SPEC`, `BR_RETURN_SPEC`, and `BR_INDIRECT_SPEC`. Integration is through standard architectural event expansion; risk is absent local descriptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/bus.json`
Purpose: A78 bus/cycle file. It extends the usual bus set with `CNT_CYCLES`, separating constant-frequency timer-style cycles from `CPU_CYCLES`. Integration role is important for metric authors choosing frequency-stable vs core-clock denominators; risk is no local explanation of when to prefer each denominator.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/cache.json`
Purpose: A78 cache/TLB catalog with added latency-miss granularity. Beyond the A77-style hierarchy, it introduces `L1D_CACHE_LMISS_RD`, `L1I_CACHE_LMISS`, `L2D_CACHE_LMISS_RD`, and `L3D_CACHE_LMISS_RD` to isolate misses with added latency. Integration is richer cache-effectiveness analysis; study risk is that “LMISS” is only name-signaled here, so consumers must verify exact semantics externally.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/exception.json`
Purpose: A78 exception alias set. It mirrors A77’s visible/trap exception coverage, including `MEMORY_ERROR`. Integration is standard perf event cataloging; risk is minimal local narrative.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/instruction.json`
Purpose: A78 instruction and micro-op-facing event list. New important symbols are `OP_RETIRED` and `OP_SPEC`, enabling micro-op based metrics in addition to retired/speculative instruction classes. Integration role is broader topdown-style analysis; study risk is mixing instruction and micro-op units in one file.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/memory.json`
Purpose: A78 memory-access alias set. It remains the aggregate/read/write plus remote and unaligned-speculative layout. Integration is unchanged from A77; risk is still low metadata density.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/pipeline.json`
Purpose: A78 pipeline file with topdown-relevant stall refinement. Besides `STALL_FRONTEND`/`STALL_BACKEND`, it adds `STALL`, slot counters (`STALL_SLOT_BACKEND`, `STALL_SLOT_FRONTEND`, `STALL_SLOT`), and `STALL_BACKEND_MEM`. Integration is stronger support for pipeline-efficiency metrics; study note is that cycle counters and slot counters must not be mixed without normalization.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/branch.json`
Purpose: Cortex-X1 branch alias set. It matches A78’s branch layout with predicted, mispredicted, immediate, return, and indirect speculative branch counters. Integration is standard perf naming; risk is entirely implicit semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/bus.json`
Purpose: X1 bus/cycle alias file. It includes `CNT_CYCLES` alongside the core/bus counters, matching A78. Integration supports choosing architectural timer cycles vs core cycles in metrics; risk is no usage guidance locally.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/cache.json`
Purpose: X1 cache/TLB hierarchy with latency-miss additions. The symbol set matches A78, including `*_LMISS_*` signals for L1/L2/L3 miss latency visibility. Integration supports perf cache metrics on X1; risk is that the file is name-only.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/exception.json`
Purpose: X1 exception alias file. It keeps the standard ARM exception/trap breakdown through `EXC_TRAP_FIQ`. Integration is mechanical; study note is that only names are present.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/instruction.json`
Purpose: X1 instruction event list. It matches A78’s richer set with `OP_RETIRED`/`OP_SPEC` plus retired branches and speculative operation classes. Integration is as the instruction source for operation-mix and topdown-style analysis; risk is mixed event units.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/memory.json`
Purpose: X1 memory event aliases. It includes aggregate/read/write access, remote access, and unaligned speculative counters. Integration is simple; risk is sparse self-documentation.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/pipeline.json`
Purpose: X1 pipeline/topdown stall alias file. It matches A78 with total, frontend/backend, slot, and backend-memory stall signals. Integration is strong support for slot-normalized efficiency metrics; study note is that slot width is not declared here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/branch.json`
Purpose: Cortex-X2 branch-event aliases. It keeps the X1/A78 speculative branch classes. Integration is standard and description-free; risk is entirely external semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/bus.json`
Purpose: X2 bus/cycle alias set. It mirrors X1 with `CPU_CYCLES`, `BUS_*`, and `CNT_CYCLES`. Integration supports both core-clock and constant-counter denominators; risk is identical ambiguity about consumer choice.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/cache.json`
Purpose: X2 cache/TLB hierarchy file. It matches X1’s broad set with LL/L1/L2/L3 plus latency-miss signals. Integration is standard perf cache exposure; study note is that no event descriptions are embedded.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/exception.json`
Purpose: X2 exception-event aliases. It is the same visible/trap exception coverage seen on X1/A78. Integration is straightforward; risk is low local specificity.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/instruction.json`
Purpose: X2 instruction catalog with a major SVE/FP expansion. In addition to A78/X1 symbols, it adds `ASE_INST_SPEC`, `SVE_INST_SPEC`, predicate-shape counters, first-fault SVE loads, FP precision counters, and `ASE_SVE_INT{8,16,32,64}_SPEC`. Integration role is enabling vector/SVE operation-mix analysis; risk is that all semantics are name-based and consumers must distinguish instruction counts from op-class counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/memory.json`
Purpose: X2 memory file with alignment and MTE extensions. New important entries are `LDST_ALIGN_LAT`, `LD_ALIGN_LAT`, `ST_ALIGN_LAT`, and `MEM_ACCESS_CHECKED{,_RD,_WR}` for tag-checked accesses. Integration broadens memory diagnostics into alignment and Memory Tagging Extension visibility; risk is that “checked” and latency events are count-per-cycle style names whose exact increment model is not restated here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/pipeline.json`
Purpose: X2 pipeline/topdown stall aliases. It matches X1/A78 with total, slot, frontend/backend, and backend-memory stall signals. Integration supports slot-based topdown metrics; study note is that there is still no local slot-width declaration.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/trace.json`
Purpose: X2 trace/trigger event aliases rather than execution-performance counters. Important symbols are `TRB_WRAP`, `TRCEXTOUT0-3`, and `CTI_TRIGOUT4-7`. Integration is with trace buffer/ETE/CTI observability in perf; risk is that these events are control/debug oriented and easy to misuse in throughput analyses.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/bus.json`
Purpose: Neoverse-N1 bus event file with strong local documentation. It defines `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, and `BUS_ACCESS_WR`, explicitly describing beat-counted external-bus transactions and duplicate-cycle behavior. Integration is as a documented bus-traffic source for perf; study note is that the lack of `CPU_CYCLES` here is intentional because that lives in `general.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/exception.json`
Purpose: documented N1 exception taxonomy. It covers architecturally visible exceptions, local vs trapped variants, and gives unusually detailed descriptions of abort and FIQ/IRQ semantics. Integration is high-quality source metadata for perf exception reporting; risk is minimal beyond the fact that “taken locally” vs “not taken locally” is essential to interpret paired counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/general.json`
Purpose: N1 general core-cycle file. It only publishes `CPU_CYCLES`, explicitly defined as the physical CPU logic clock. Integration role is as the denominator for many metrics; risk is none beyond distinguishing it from timer-style counters on later CPUs.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l1d_cache.json`
Purpose: documented N1 L1D cache event set. It covers accesses, refills, read/write splits, inner/outer sources, victim/clean writebacks, and invalidations, with detailed notes on atomic operations and exclusions. Integration is a good base for L1D effectiveness metrics; study risks are the nuanced exclusion rules and that counts can reflect cache-line or access granularity depending on event.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l1i_cache.json`
Purpose: N1 L1I cache event definitions. It contains only `L1I_CACHE_REFILL` and `L1I_CACHE`, both clearly described. Integration is simple instruction-cache miss/access accounting; risk is limited because the surface area is small.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l2_cache.json`
Purpose: N1 L2 unified-cache event set. It includes access, refill, writeback, allocate, read/write split, victim/clean writeback, and invalidation events. Integration is as the L2 backing for miss-ratio/MPKI metrics; study note is that `L2D_CACHE_ALLOCATE` is marked `TBD`, so consumers should avoid overclaiming its semantics from this file alone.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l3_cache.json`
Purpose: N1 L3 cache event definitions. It provides allocate, refill, access, and `L3D_CACHE_RD`, but only the first three are clearly described and `L3D_CACHE_RD` is `TBD`. Integration is for last-level cache metrics when present; risk is incomplete local semantics for read-only L3 access.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/ll_cache.json`
Purpose: N1 last-level cache read-return view. `LL_CACHE_RD` and `LL_CACHE_MISS_RD` are explicitly tied to `CPUECTLR.EXTLLC` and distinguish external-cluster reads that hit or miss in system-level cache. Integration is critical for LL-cache hit/miss metrics; study note is that meaning changes with the external-LLC control bit.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/memory.json`
Purpose: N1 memory-access and error file. It exposes `MEM_ACCESS*`, `MEMORY_ERROR`, and `REMOTE_ACCESS` with precise descriptions about LSU-issued transactions, atomic participation, and remote-mesh sourcing. Integration is for memory traffic and fault diagnostics; risk is that access counts can reflect split transactions rather than source-language loads/stores.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/metrics.json`
Purpose: N1 derived metric definitions. Important symbols include IPC, branch/DTLB/ITLB/cache miss ratios and MPKIs, operation-mix percentages, and stalled-cycle percentages, all expressed from the event names defined in sibling JSON files. Integration is direct into perf metric evaluation; risks are division-by-zero if denominators vanish and the assumption that referenced events are available and comparable on the target PMU.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/retired.json`
Purpose: N1 architecturally retired event definitions. It covers `SW_INCR`, `INST_RETIRED`, context/TTBR writes, `BR_RETIRED`, and `BR_MIS_PRED_RETIRED`, with good operational notes. Integration is the retired-side anchor for IPC and branch metrics; study note is that `SW_INCR` is explicitly software-instrumentation oriented, not hardware-observed work.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/spe.json`
Purpose: N1 statistical profiling extension event file. It defines sample population, accepted samples, filtrated samples, and collisions. Integration is into SPE-related observability rather than classic PMU performance ratios; risk is that these counters describe sampling pipeline behavior, not workload execution directly.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/spec_operation.json`
Purpose: N1 speculative operation taxonomy. It enumerates speculative branches, loads/stores, exclusives, integer/SIMD/FP/crypto, branch subtypes, barriers, and release/acquire operations, each with local descriptions. Integration is the source for operation-mix metrics; study note is that everything here is speculative execution based, so it should not be interpreted as architecturally retired work.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/stall.json`
Purpose: N1 high-level stall counters. It only defines `STALL_FRONTEND` and `STALL_BACKEND`, with descriptions stating “all frontend/backend slots were empty” when each counts. Integration is for coarse cycle-accounting metrics; risk is that there are no slot-count complements in this file, unlike later cores.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/tlb.json`
Purpose: N1 TLB and translation-walk event set. It covers L1/L2 instruction/data TLB accesses and refills, walk counts, and read/write splits, with detailed exclusions around faults, AT instructions, maintenance, and hardware prefetch. Integration supports TLB miss ratios and MPKIs; study note is that walk counts may include partial translations and preload-triggered walks.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/bus.json`
Purpose: Neoverse-N2-v2 documented bus traffic file. It matches N1’s `BUS_ACCESS*` and `BUS_CYCLES` semantics. Integration is identical to N1; risk is low.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/exception.json`
Purpose: N2-v2 documented exception taxonomy. It mirrors N1’s local/trapped distinction and detailed abort descriptions. Integration is standard perf exception mapping; study note is that wording is slightly modernized but the event surface is stable.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/fp_operation.json`
Purpose: N2-v2 floating-point precision and scaling event set. It introduces `FP_HP_SPEC`, `FP_SP_SPEC`, `FP_DP_SPEC`, `FP_SCALE_OPS_SPEC`, and `FP_FIXED_OPS_SPEC`. Integration supports precision-mix and arithmetic-intensity metrics; risk is that these are speculative-op counters, not retired FP instruction counts.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/general.json`
Purpose: N2-v2 general clock-source definitions. It exposes both `CPU_CYCLES` and constant-frequency `CNT_CYCLES`. Integration is important for choosing stable-clock vs core-clock denominators in metrics; study note is that only `CPU_CYCLES` appears in the visible metric formulas here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/l1d_cache.json`
Purpose: N2-v2 L1D cache file. It extends N1-style L1D coverage with `L1D_CACHE_LMISS_RD` for added-latency read misses while retaining refill/source/writeback/invalidation detail. Integration improves latency-aware L1D analysis; risk is that only one latency-miss subtype is present here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/l1i_cache.json`
Purpose: N2-v2 L1I cache event set. It adds `L1I_CACHE_LMISS` on top of refill and access. Integration supports distinguishing total L1I misses from misses that incurred added latency; risk is that “LMISS” meaning is still concise.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/l2_cache.json`
Purpose: N2-v2 L2 cache file. It is similar to N1 but `L2D_CACHE_ALLOCATE` is now defined, and `L2D_CACHE_LMISS_RD` adds latency-sensitive read-miss tracking. Integration underpins richer L2 miss/latency analysis; study note is that the file still models L2 as unified even when read/write semantics are split.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/l3_cache.json`
Purpose: N2-v2 L3 cache definitions. It provides access, refill, allocate, read-only access, and `L3D_CACHE_LMISS_RD` latency misses. Integration supports L3 MPKI and miss-rate metrics; risk is that only read-latency miss visibility is surfaced.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/ll_cache.json`
Purpose: N2-v2 LL-cache read-return counters. As on N1, `LL_CACHE_RD`/`LL_CACHE_MISS_RD` change meaning based on `CPUECTLR.EXTLLC`, counting either external LLC or L3 behavior. Integration is central for LL hit/miss metrics; risk is environment-dependent semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/memory.json`
Purpose: N2-v2 memory traffic file with alignment and MTE visibility. Beyond N1’s access/error/remote events, it adds `LDST_ALIGN_LAT`, `LD_ALIGN_LAT`, `ST_ALIGN_LAT`, and `MEM_ACCESS_CHECKED{,_RD,_WR}`. Integration broadens memory diagnostics and MTE observability; study note is that several counters are phrased as “in a cycle,” signaling count-model nuances.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/metrics.json`
Purpose: N2-v2 metric catalog, including classic ratios plus topdown-style pseudo-metrics. Important configuration includes `#slots`, `strcmp_cpuid_str(...)` conditionals, named metrics like `ipc_rate`, `retired_rate`, and placeholder-like `ArchStdEvent` entries `backend_bound`, `frontend_bound`, `bad_speculation`, `retiring`. Integration is perf metric expression evaluation; key risks are denominator-zero cases, model-specific conditional logic, and mixed naming conventions (`MetricName` vs `ArchStdEvent` pseudo-metrics).

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/retired.json`
Purpose: N2-v2 retired-event file. It matches N1 but adds `OP_RETIRED`, enabling retired micro-op based calculations. Integration is stronger topdown support; study note is that `OP_RETIRED` counts micro-operations per commit cycle, not architected instructions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/spe.json`
Purpose: N2-v2 SPE sampling event set. It mirrors N1 with population/feed/filtrate/collision counters. Integration remains SPE observability; risk is minimal.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/spec_operation.json`
Purpose: N2-v2 speculative operation taxonomy. It extends N1 with explicit `OP_SPEC` and `ASE_INST_SPEC`, while otherwise covering branches, memory classes, exclusives, SIMD/FP/crypto, and barriers. Integration feeds both operation-mix and topdown wasted-work metrics; risk is mixed instruction-level and micro-op-level counters in one namespace.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/stall.json`
Purpose: N2-v2 stall-event file with slot-aware topdown data. It defines `STALL_FRONTEND`, `STALL_BACKEND`, `STALL`, slot counters, and `STALL_BACKEND_MEM`, with descriptions linking cycles to slot occupancy. Integration is the core dependency for N2 topdown formulas; study note is that later N3 adds much finer sub-breakdowns not present here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/sve.json`
Purpose: N2-v2 SVE event taxonomy. It covers total SVE ops, predicate usage shape, first-fault loads, and mixed SIMD/SVE integer-width classes. Integration supports SVE effectiveness and operation-mix metrics; risk is that all counts are speculative and predicate counters are percentages only when normalized carefully.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/tlb.json`
Purpose: N2-v2 TLB/walk event set. It largely matches N1 but updates walk descriptions to explicitly include some translation faults and preload-triggered walks. Integration supports all visible TLB miss metrics; study note is that walk semantics are slightly broader than the older N1 wording.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/trace.json`
Purpose: N2-v2 trace/trigger observability file. It defines `TRB_WRAP`, `TRCEXTOUT0-3`, and `CTI_TRIGOUT4-7` with clear event-source descriptions. Integration is debug/trace oriented; risk is that these counters are orthogonal to throughput/performance metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/bus.json`
Purpose: Neoverse-N3 bus traffic file. It matches the N2-v2/N1 documented `BUS_ACCESS*` surface. Integration is unchanged; study note is that N3 innovation appears elsewhere, not in bus events.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/exception.json`
Purpose: N3 exception taxonomy. It matches N2-v2’s detailed exception/trap definitions. Integration is standard; risk is low.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/fp_operation.json`
Purpose: N3 FP precision/scaling event set. It matches N2-v2 with HP/SP/DP and scalable vs fixed op counters. Integration is for FP precision mix and ops-per-cycle metrics; risk is speculative-count interpretation.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/general.json`
Purpose: N3 general clock file. It defines `CPU_CYCLES` and constant-frequency `CNT_CYCLES`. Integration is standard denominator selection for metrics; risk is none.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l1d_cache.json`
Purpose: N3 L1D cache file with prefetch/demand refinements. New important symbols are `L1D_CACHE_RW`, `L1D_CACHE_HWPRF`, and `L1D_CACHE_REFILL_HWPRF`, which separate demand load/store from hardware-prefetch traffic. Integration supports prefetch-awareness in L1 analysis; study note is that unlike N2-v2, this visible file omits explicit `L1D_CACHE_REFILL_RD/WR` entries.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l1i_cache.json`
Purpose: N3 L1I cache set. It retains refill/access plus `L1I_CACHE_LMISS`. Integration is identical to N2-v2; risk is low.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l2_cache.json`
Purpose: N3 L2 cache file with demand/prefetch and instruction/data refinement. It adds `L2I_CACHE`, `L2I_CACHE_REFILL`, `L2I_CACHE_LMISS`, `L2D_CACHE_RW`, `L2I_CACHE_RD`, `L2D_CACHE_PRF`, and `L2D_CACHE_REFILL_PRF` beyond the usual unified-cache events. Integration makes N3’s L2 analysis materially richer; study note is that the file mixes unified-cache framing with explicit data-vs-instruction substreams.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l3_cache.json`
Purpose: N3 L3 cache file. It includes prior L3 access/refill/read/latency-miss events and adds `L3D_CACHE_MISS` for explicit miss counts. Integration improves last-level cache accounting; risk is potential overlap between `L3D_CACHE_REFILL`, `L3D_CACHE_LMISS_RD`, and `L3D_CACHE_MISS` if a consumer assumes they are interchangeable.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/ll_cache.json`
Purpose: N3 LL-cache event set broadened beyond read-only views. It adds aggregate `LL_CACHE`, `LL_CACHE_MISS`, and `LL_CACHE_REFILL` alongside read-only variants. Integration supports more complete last-level accounting; study note is that meaning still depends on external LLC mode via `CPUECTLR.EXTLLC`.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/memory.json`
Purpose: N3 memory file with the richest visible scope. In addition to N2-v2’s access/alignment/MTE counters, it adds outstanding-per-cycle and fetch counters: `INST_FETCH_PERCYC`, `MEM_ACCESS_RD_PERCYC`, and `INST_FETCH`. Integration supports latency-style and frontend-demand analysis; risk is mixed count domains between per-cycle occupancy counters and transaction counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/metrics.json`
Purpose: N3 metric catalog with detailed topdown decomposition. Important symbols include many frontend/backend sub-bound metrics, branch subtype ratios, FP precision/intensity metrics, SVE predicate effectiveness, and pseudo-metrics `backend_bound`, `frontend_bound`, `bad_speculation`, and `retiring`; formulas visibly assume a 5-slot machine in several expressions. Integration is advanced perf metric evaluation; major risks are denominator-zero handling, strong dependence on many subtype events, and hardcoded slot-width/model assumptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/retired.json`
Purpose: N3 retired-event file with detailed branch retirement breakdown. New important symbols include `PC_WRITE_RETIRED`, direct/indirect/return retired counts, taken-only counts, and correctly/mispredicted retired subtypes such as `BR_RETURN_MIS_PRED_RETIRED`. Integration enables much finer branch-effectiveness metrics than N1/N2/V1; study note is that this file is the retired-side counterpart to the simpler speculative branch files.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/spe.json`
Purpose: N3 SPE file with extended sample categorization. Beyond the base sample counters, it adds sample-feed subtypes for branches, loads, stores, generic operation filters, event filters, and latency-threshold filters. Integration supports debugging SPE filter behavior; risk is that these are sampler-pipeline counters, not workload-intrinsic rates.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/spec_operation.json`
Purpose: N3 speculative operation taxonomy. Compared with N2-v2, it drops some older unaligned/branch-subtype entries in the visible chunk and adds compare-and-swap locality counters `CAS_NEAR_PASS`, `CAS_NEAR_SPEC`, and `CAS_FAR_SPEC`. Integration supports operation-mix plus atomic locality analysis; study note is that the visible set is less branch-granular here because retired.json carries more control-flow detail.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/stall.json`
Purpose: N3 stall file is the richest visible stall taxonomy. It keeps total/slot/frontend/backend signals and adds many cause-specific counters such as `STALL_FRONTEND_MEMBOUND`, `STALL_FRONTEND_FLOW`, `STALL_FRONTEND_FLUSH`, `STALL_BACKEND_TLB`, `STALL_BACKEND_BUSY`, and `STALL_BACKEND_RENAME`. Integration is the backbone of N3 topdown metrics; risk is that these counters are interrelated subsets and should not be summed blindly without knowing partition properties.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/sve.json`
Purpose: N3 SVE event set. It matches N2-v2 with total SVE ops, predicate-shape counters, first-fault loads, and SIMD/SVE integer-width classes. Integration is for SVE mix/effectiveness metrics; risk is speculative-count interpretation.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/tlb.json`
Purpose: N3 TLB file with the deepest visible translation-walk breakdown. Beyond standard access/refill/walk counters, it adds per-cycle walk occupancy, hardware update/step counts, and large-vs-small page walk classification for both DTLB and ITLB. Integration supports detailed page-size and walk-cost analysis; study note is that several counters explicitly include faulting walks except where page size would be undefined.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/trace.json`
Purpose: N3 trace/trigger observability file. It extends N2-v2 with `TRB_TRIG` while keeping wrap, ETE external outputs, and CTI trigger outputs. Integration is trace/debug support; risk is accidental misuse in PMU performance studies.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/bus.json`
Purpose: Neoverse-V1 documented bus event file. It matches the N1-style bus transfer semantics. Integration is unchanged; risk is low.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/exception.json`
Purpose: V1 documented exception taxonomy. It is effectively N1/N2-style with detailed local/trapped exception semantics. Integration is standard; study note is that V1 inherits the same exception-model structure.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/fp_operation.json`
Purpose: V1 FP operation file is intentionally narrow. It only defines `FP_SCALE_OPS_SPEC` and `FP_FIXED_OPS_SPEC`, exposing throughput-style FP op counts rather than precision-specific splits. Integration is for arithmetic-intensity metrics, not FP precision mix; risk is that users expecting `FP_HP/SP/DP_SPEC` will not find them here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/general.json`
Purpose: V1 general clock-source file. It provides `CPU_CYCLES` and `CNT_CYCLES`, with the latter described simply as constant-frequency cycles. Integration supports denominator choice in V1 metrics; risk is minimal.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/l1d_cache.json`
Purpose: V1 L1D cache file. It matches N2-v2-style documented L1D coverage, including `L1D_CACHE_LMISS_RD`, refill/source splits, and writeback/invalidation variants. Integration supports latency-aware L1D metrics; risk is none beyond the usual cache-line vs access-count distinctions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/l1i_cache.json`
Purpose: V1 L1I cache set. It provides refill, access, and `L1I_CACHE_LMISS`. Integration is identical to N2-v2/N3; risk is low.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/l2_cache.json`
Purpose: V1 L2 unified-cache file. It includes access/refill/writeback/allocate/read/write/invalidation events plus `L2D_CACHE_LMISS_RD`. Integration supports unified-L2 effectiveness and latency metrics; study note is that `L2D_CACHE_ALLOCATE` remains `TBD` here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/l3_cache.json`
Purpose: V1 L3 cache definitions. It includes access/refill/allocate, `L3D_CACHE_RD`, and `L3D_CACHE_LMISS_RD`; `L3D_CACHE_RD` remains `TBD`. Integration is for L3 metrics on V1; risk is incomplete local read-access semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/ll_cache.json`
Purpose: V1 LL-cache read-return counters. It matches N1’s `LL_CACHE_RD`/`LL_CACHE_MISS_RD` with `CPUECTLR.EXTLLC`-conditioned meaning. Integration is direct support for LL hit/miss metrics; risk is environment dependence.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/memory.json`
Purpose: V1 memory-access/error/remote file. It mirrors N1 without the later N2/N3 alignment or MTE additions. Integration is classic memory traffic/error accounting; study note is that split transaction behavior still applies to counts.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/metrics.json`
Purpose: V1 metric catalog. It mixes classic miss-ratio/MPKI/operation-mix metrics with topdown pseudo-metrics `backend_bound`, `frontend_bound`, `bad_speculation`, and `retiring`, and visibly assumes an 8-slot machine in some formulas. Integration is perf metric evaluation for V1; risks are denominator-zero conditions and hardcoded slot-width assumptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/retired.json`
Purpose: V1 retired-event set. It matches N2-style coverage with `OP_RETIRED` added to the N1 retired branch/context/core counters. Integration is required for IPC and topdown retiring/bad-speculation formulas; risk is unit mismatch between instructions and micro-ops.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/spe.json`
Purpose: V1 SPE sampling file. It keeps the base `SAMPLE_POP`, `SAMPLE_FEED`, `SAMPLE_FILTRATE`, and `SAMPLE_COLLISION` counters. Integration is SPE observability only; risk is minimal.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/spec_operation.json`
Purpose: V1 speculative operation taxonomy. It is broad like N2-v2, including `OP_SPEC`, unaligned accesses, branches, barriers, SIMD/FP/crypto, release/acquire, and `ASE_INST_SPEC`. Integration feeds both mix and topdown formulas; study note is that FP precision-specific counters live elsewhere or are absent for V1.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/stall.json`
Purpose: V1 stall/topdown support file. It includes coarse cycle stalls, slot stalls, total stall, and `STALL_BACKEND_MEM`, but not N3’s fine-grained subtype decomposition. Integration supports the V1 topdown formulas in `metrics.json`; risk is that the file exposes slot counters without declaring slot width locally.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/sve.json`
Purpose: V1 SVE event file. It tracks total SVE ops, predicate shapes, and first-fault loads, but is narrower than N2/N3 because it lacks `SVE_PRED_NOT_FULL_SPEC` and integer-width SIMD/SVE class counters in the visible prompt. Integration is for SVE mix/effectiveness metrics where available; study note is that V1’s visible SVE surface is smaller than later Neoverse cores.
