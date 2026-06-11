## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/other.json`
Defines A64FX miscellaneous raw PMU events outside the pipeline/SVE taxonomies: `UOP_SPLIT`, the `LD_COMP_WAIT*` stall-family (`0x180`-`0x188`), commit-width buckets (`_0INST_COMMIT`..`_4INST_COMMIT`), `UOP_ONLY_COMMIT`, `SINGLE_MOVPRFX_COMMIT`, `EA_CORE`, and L1/L2 hardware-prefetch request counters. It depends only on raw `EventCode` mappings and likely complements sibling files when `perf` builds the vendor event table; risks are mixed units in one file (cycles, events, energy), underscored event names that are awkward as user-facing aliases, and a few descriptions whose “L1 miss” wording still says “waits for L2 cache access.”

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/pipeline.json`
Captures A64FX pipeline-occupancy and cache-pipeline events, starting with architected `STALL_FRONTEND`/`STALL_BACKEND` aliases and then raw EAG/EX/FL/PRX execution-pipe valid counters, predicate-count counters, L1/L1I/L2 pipeline valid/complete counters, and gather/scatter flow events. Dependencies are a mix of `ArchStdEvent` aliases and raw `EventCode`s, so this file bridges generic topdown-style stall names with Fujitsu-specific microarchitectural signals. Study notes: predicate-count events are lane-weighted rather than instruction-counted, and gather/scatter counters are highly implementation-specific, so ratios need care.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/sve.json`
This is a pure alias file for A64FX SVE/SIMD-related architected events such as `SIMD_INST_RETIRED`, `SVE_INST_RETIRED`, `UOP_SPEC`, `SVE_MATH_SPEC`, load/store classes, and fixed/scalable FP op counters. It depends entirely on external `ArchStdEvent` definitions rather than local raw encodings, so its integration role is to declare that A64FX supports those standard names in `perf`. Main risk is interpretability: there are no local descriptions or corrections here, so semantics come wholly from the generic ARM PMU definitions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/core-imp-def.json`
A tiny Monaka implementation-defined override file that only reintroduces `L1I_CACHE_PRF` with a Monaka-specific description. It depends on the generic architected event name and exists to patch vendor wording into the generated PMU event catalog. Risk is minimal but the file is entirely declarative and only meaningful when combined with the generic ARM event set.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/cycle_accounting.json`
Defines Monaka cycle-accounting raw events around backend wait causes and commit width: `LD_COMP_WAIT*`, `EU_COMP_WAIT`, `FL_COMP_WAIT`, `BR_COMP_WAIT`, `ROB_EMPTY*`, `WFE_WFI_CYCLE`, `RETENTION_CYCLE`, `_0INST_COMMIT`..`_5INST_COMMIT`, `UOP_ONLY_COMMIT`, and L2-miss-specific wait variants. It is raw-code only and pairs naturally with `stall.json`, `gcycle.json`, and `pipeline.json` to explain where cycles go. Risks: counters are heterogeneous and not obviously mutually exclusive, and several descriptions extend the memory hierarchy to L3, which is a semantic change from A64FX.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/energy.json`
Defines Monaka energy-related raw events: `EA_CORE`, `EA_L3`, and `EA_LDO_LOSS`. Integration is straightforward vendor PMU exposure for energy accounting, with no dependencies beyond the raw event encodings. The main study note is that the file gives no scaling factor or unit conversion, so consumers need external documentation to turn counts into physical energy.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/exception.json`
Maps standard ARM exception events for Monaka, including `EXC_TAKEN`, `EXC_RETURN`, `EXC_UNDEF`, `EXC_SVC`, aborts, IRQ/FIQ, `EXC_SMC`, and `EXC_HVC`. It depends entirely on `ArchStdEvent` names, so its role is compatibility declaration rather than custom behavior. Risk is low; the file adds no Monaka-specific trap detail beyond the generic taxonomy.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/fp_operation.json`
This is Monaka’s broad floating-point taxonomy: three raw custom events (`FP_MV_SPEC`, `FP_LD_SPEC`, `FP_ST_SPEC`) plus a large `ArchStdEvent` surface for ASE/SVE FP classes, precision splits, divide/sqrt/FMA/mul/addsub, reductions, BF16/FP8 minimum-type counters, and fixed vs scalable op counts. It feeds operation-mix and arithmetic-intensity analysis and depends heavily on generic ARMv9 event semantics. Main risk is semantic mismatch between instruction-counting intuition and lane-weighted operation counters, especially for `*_OPS_SPEC` events and the BF16/FP8 families.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/gcycle.json`
Defines Monaka global/frequency-residency cycle counters: `GCYCLES` at 100MHz, `FL0_GCYCLES` through `FL15_GCYCLES`, plus `RETENTION_GCYCLES` and `RETENTION_COUNT`. These raw counters are useful for DVFS-state residency and low-power-state analysis rather than instruction execution. Risk: they are not directly comparable to `CPU_CYCLES`, and the file does not explain what the 16 frequency levels map to physically.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/general.json`
Declares the two baseline architected counters `CPU_CYCLES` and `CNT_CYCLES` with Monaka-local descriptions. This file supplies common denominators for metrics and ties Monaka into the standard ARM cycle vocabulary. Study note: the distinction between core-clock cycles and constant-frequency system-counter cycles matters for any throughput or residency metric.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/hwpf.json`
Defines Monaka hardware-prefetch request counters across cache levels: L1/L2/L3 stream, stride, target (`PFTGT`), other-cause, and `L1IHWPF_NEXTLINE_PF`. It depends only on raw encodings and complements cache files when analyzing prefetch activity. Risk: these are request counts, not usefulness or hit counters, so they should not be read as “good prefetches.”

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l1d_cache.json`
A comprehensive Monaka L1D cache event file mixing architected aliases with raw demand subevents like `L1D_CACHE_DM*`, `L1D_CACHE_REFILL_DM*`, and `L1D_CACHE_BTC`. It underpins demand/prefetch/hit/refill/writeback studies and is a likely dependency for generic cache metrics exposed by `perf`. Risks are overlap and interpretation: some events are architected supersets, some are demand-only subsets, and `BTC` is a coherence/exclusive-upgrade signal rather than a simple miss/hit indicator.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l1i_cache.json`
Defines Monaka L1I cache coverage with architected aliases plus raw demand read and demand-refill events (`L1I_CACHE_DM_RD`, `L1I_CACHE_REFILL_DM_RD`). Its role is instruction-fetch-side cache effectiveness and front-end latency analysis, while still fitting the standard ARM event namespace. Risk is that software-prefetch and hardware-prefetch behavior is mostly expressed through aliases, so the concrete raw breakdown is thinner than on the data side.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l2_cache.json`
Covers Monaka unified L2 cache and L2 instruction-TLB events, combining standard ARM aliases with raw demand/refill/writeback subevents such as `L2D_CACHE_DM*`, `L2D_CACHE_REFILL_DM_WR_EXCL`, `L2D_CACHE_WB_*`, `L2D_CACHE_FB`, and `L2D_CACHE_BTC`. It integrates L1 miss behavior with outer-cache and coherence analysis. Risks: cache and TLB topics share one file, and several architected aliases are broader than the raw demand-only counters, so derived ratios must choose the right scope.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l3_cache.json`
Defines Monaka L3/LL behavior and locality decomposition, including `L2D_CACHE_REFILL_L3D_CACHE`, explicit L3 hit/miss families, demand vs prefetch variants, `PFTGT_HIT`, and local/remote socket or NUMA-source buckets. This is the key file for last-level access source attribution and for Monaka’s `LL_CACHE*` aliases. Risks are explicitly documented in the file itself: several L3 miss/hit counters “may count inaccurately,” so they should be treated as directional rather than exact.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/ll_cache.json`
Provides thin architected aliases `LL_CACHE_RD` and `LL_CACHE_MISS_RD` using the Monaka L3 semantics. Its role is compatibility with generic “last-level cache” tooling while delegating real meaning to sibling `l3_cache.json`. Risk is inherited ambiguity: any inaccuracy or scope caveat on Monaka’s L3 counters propagates here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/memory.json`
A minimal Monaka file exposing `MEM_ACCESS` and `MEM_ACCESS_RD` as architected aliases. It depends on ARM generic memory-access semantics and likely serves generic `perf stat` reporting. Study note: write-side traffic is implied by `MEM_ACCESS` but not separately surfaced here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/pipeline.json`
Defines Monaka pipeline occupancy and pipeline-adjacent stall signals: EAG/EX/FL/store-pipe valid counters, predicate-count counters, L1/L1I/L2 pipeline activity, gather/scatter flow counts, and architected `STALL_*` aliases for TLB/store/interlock subcauses. It is more elaborate than the A64FX file and exposes Monaka-specific execution/store structures like `STEA_VAL`, `STEB_VAL`, `STFL_VAL`, and `STPX_VAL`. Risks include non-obvious predicate normalization constants (32 or 64), event ordering differences vs A64FX, and mixed counting domains in one file.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/retired.json`
Defines Monaka retirement-oriented architected aliases: software increment, instruction retired, context ID write, branch retired, branch mispredict retired, `OP_RETIRED`, and `UOP_RETIRED`. These are foundational denominators for IPC, branch quality, and speculative-vs-retired comparisons. Risk is conceptual: `OP_RETIRED` and `UOP_RETIRED` are both micro-op flavored and easy to confuse without ARM PMU context.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/spec_operation.json`
This file is Monaka’s non-FP speculative/operation taxonomy: standard `ArchStdEvent` classes for branches, memory ops, barriers, integer ops, crypto, PC writes, and scalable/fixed integer op counts, plus raw custom events like `PRD_SPEC`, `IEL_SPEC`, `IREG_SPEC`, `BC_LD_SPEC`, `DCZVA_SPEC`, `EFFECTIVE_INST_SPEC`, index-mode counters, and `UOP_SPLIT`. It is central for operation-mix analysis and complements `sve.json` and `fp_operation.json`. Risk: many descriptions say “architecturally executed” even under `*_SPEC`, so readers need to rely on ARM PMU naming rules rather than plain English alone.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/stall.json`
Defines a full architected stall hierarchy for Monaka: frontend/backend, slot-based, memory-bound, cache-level, rename, flow, flush, atomic, and memcpy/set subcauses. It is purely `ArchStdEvent` driven and appears intended as the semantic backbone for topdown-like analysis. Main risk is assuming additivity: the descriptions imply parent/child relationships, but the file does not prove disjoint partitions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/sve.json`
Monaka’s SVE file is extensive, covering retired/speculative SIMD/SVE instruction counts, integer/FP/non-FP mixes, permutes, predicate generation, MOVPRFX subtypes, load/store/prefetch families, reductions, fixed/scalable precision op counts, and integer dot/MMLA events. It is entirely architected-name based, so its value is in exposing broad ARMv9/SVE compatibility rather than custom encodings. Risks are the usual SVE ones: many counters are lane- or predicate-sensitive, not one-count-per-instruction.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/tlb.json`
A large Monaka TLB schema combining architected walk/access aliases with raw per-page-size access/refill counters for L1I, L1D, L2I, and L2D over page sizes from 4K to 16G. It is the most page-size-specific file in this subset and supports both miss-rate and walk-latency studies. Risks: accesses and refills are easy to conflate, and the file gives no explicit aggregation rules beyond naming.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/trace.json`
Defines a small trace/debug event surface via architected aliases: `TRB_WRAP`, `TRB_TRIG`, `TRCEXTOUT0`, and `CTI_TRIGOUT4`. Its integration role is likely to expose trace/CTI events through the same PMU-event infrastructure used for performance counters. Risk is low; it is orthogonal to most compute/cache metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/core-imp-def.json`
HiSilicon Hip08’s implementation-defined file mixes extra architected aliases for cache/TLB read/write/refill/writeback/invalidate events with raw frontend, prefetch, and memory-stall counters such as `IQ_IS_EMPTY`, `IF_IS_STALL`, `FETCH_BUBBLE`, `PRF_REQ`, `HIT_ON_PRF`, `EXE_STALL_CYCLE`, `MEM_STALL_ANYLOAD`, `MEM_STALL_L1MISS`, and `MEM_STALL_L2MISS`. It is the event-definition substrate that sibling Hip08 metrics rely on. Risks are terse naming, vendor-specific semantics, and dependence on raw codes later referenced numerically in metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/metrics.json`
Defines a sizeable derived-metric layer for Hip08: Topdown L1/L2/L3, branch and flush decomposition, core vs memory bound, cache/TLB miss metrics, and raw-event-based formulas using explicit selectors like `armv8_pmuv3_0@event\=0x201d@`. It depends on both named architected events and sibling raw-code events from Hip08 definition files, so it is the highest-level analysis surface here. Risks are strong coupling to exact event availability, potential divide-by-zero cases, and reduced readability because some dependencies are only visible as literal event codes.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-ddrc.json`
Defines Hip08 uncore DDR controller events with `ConfigCode` selectors and `Unit: hisi_sccl,ddrc`, covering total read/write operations and DDR command categories such as precharge, active, rank change, and read/write change. It integrates with uncore PMU device naming rather than core PMU aliases. Study note: these are command/operation counters, not bandwidth metrics by themselves.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-hha.json`
Defines Hip08 HHA/home-agent uncore events, including received operation counts by source, DDR transfer sizes, spill/back-invalidate counts, snoop traffic, response traffic, and directory lookup/hit/home-migrate counters. It depends on `Unit: hisi_sccl,hha` and raw `ConfigCode`s, making it specific to uncore coherence/fabric analysis. Risk is domain specificity: names like `sdir`/`edir` and migration counters need platform knowledge to interpret correctly.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-l3c.json`
Defines Hip08 uncore L3 cache controller events for `cpipe`/`spipe` read/write/hit traffic, victim operations, retries, and dropped prefetches under `Unit: hisi_sccl,l3c`. This is slice/controller-level visibility rather than core-level cache behavior. Risk is that counts are local to the uncore unit and not normalized to bytes or latency.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip09/sys/uncore-cpa.json`
Defines Hip09 system-level CPA uncore events and two derived average-bandwidth metrics, using `ConfigCode`, `Compat`, and `Unit: hisi_sicl,cpa`. Key symbols are `cpa_cycles`, per-port read/write counters, 32B/64B read-size splits, and the `cpa_p{0,1}_avg_bw` formulas. Risks: the formulas assume cycle-based normalization without embedding wall-clock scaling, and mixed hex formatting (`0x3` vs `0x61`) is slightly inconsistent.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/branch.json`
Defines NVIDIA T410 branch-prediction events: standard `BR_MIS_PRED`/`BR_PRED` plus raw counters for BTB context updates, direction-mispredict subtypes, polymorphic indirect predictor usage/mispredicts, and indirect predictor region reclamation. It extends generic branch analysis with implementation-specific predictor internals. Risk is portability: the raw predictor-detail events are highly microarchitecture-specific and not comparable across vendors.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/brbe.json`
A single-event file exposing `BRB_FILTRATE`, the architected branch record buffer filtered-record counter. It depends only on the generic BRBE event definition and exists as a narrow compatibility declaration. Risk is minimal; utility is specialized.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/bus.json`
Defines T410 bus and CHI-facing activity with architected `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, `BUS_ACCESS_WR`, plus raw `BUS_REQUEST_*` and `L2_CHI_CBUSY0`-`CBUSY3` response-congestion counters. It supports bandwidth and interconnect-pressure analysis at the core boundary. Study note: `BUS_ACCESS` is beat-counted, so translating to bytes requires bus-width knowledge.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/exception.json`
Provides T410’s architected exception surface, including standard local exception types and extra `EXC_TRAP_*` classes for exceptions not taken locally. Its role is richer exception/trap observability than the simpler Monaka exception file. Risk is low; the long descriptions are helpful but there are no custom raw subevents to disambiguate further.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/fp_operation.json`
Defines T410 floating-point operation classes entirely through `ArchStdEvent` names: precision families, scalable vs fixed op counts, and minimum-type counters for SP/HP/BF16/FP8. It is designed for arithmetic-intensity and precision-mix metrics rather than raw instruction counting. Risk: nearly every counter is operation-weighted, so users must not equate these with instruction totals.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/general.json`
Defines T410 baseline cycle counters plus raw `CPU_SLOT`, whose description explains different increments in ST vs SMT partitioned mode. This file is crucial because many T410 metrics normalize by `CPU_SLOT` rather than `CPU_CYCLES`. Risk is that slot-based formulas implicitly depend on the SMT mode model described here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l1d_cache.json`
A very detailed T410 L1D cache taxonomy covering architected accesses/refills/writebacks/invalidation, demand vs prefetch families, inner vs outer refill sources, “first hit after prefetch” counters, LFB-hit variants, and raw outer-source subevents for LLC/DRAM/remote memory. It is the base for many sibling metrics on miss ratio and prefetch effectiveness. Risks are complexity and semantics: first-hit counters are one-time usefulness markers, not general hit counts, and several events intentionally count overlapping traffic classes.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l1i_cache.json`
Defines T410 instruction-cache behavior with architected I-cache access/refill/hit/prefetch aliases and raw events for hardware-prefetch drops, refill-read, fill-buffer entries, invalidations, prefetch requests, and prefetch-first-hit cases. It integrates front-end cache and prefetch analysis at a finer granularity than the Monaka file. Risk: this file mixes access counters, refill counters, in-flight-buffer hits, and one-shot usefulness counters, so naive ratios can be misleading.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l2d_cache.json`
Defines T410 unified L2 behavior with architected aliases and a rich raw subevent set for instruction-fetch refills, page-table-walk refills, prefetch refills, LFB hits caused by L2 HW prefetch, L1-prefetch access/refill, back-snoop virtual-aliasing, and prefetch-usefulness markers. It is central to demand/prefetch traffic decomposition between L1 and L3. Risks are high subtlety: the unified cache includes instruction-side effects, and some counters explicitly describe pending-refill/LFB-hit semantics rather than normal cache hits.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/ll_cache.json`
Defines T410’s last-level cache surface via architected `L3D_*`/`LL_CACHE_*` aliases and raw L3 demand-plus-prefetch access/refill counters like `L3D_CACHE_RWL1PRFL2PRF`, `L3D_CACHE_REFILL_RWL1PRFL2PRF`, and L1/L2-prefetch-specific subevents. It backs generic LL cache metrics and dedicated L3 prefetcher-effectiveness metrics. Risks: multiple architected names intentionally map to the same hardware behavior, and the file spans both true L3 demand traffic and prefetch-originated accesses.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/memory.json`
Defines generic T410 memory-access, memory-error, remote-access, alignment-latency, and outstanding-access-per-cycle events. It is the main source for latency-style derived metrics such as load-average latency and instruction-fetch average latency. Risk: per-cycle occupancy counters (`*_PERCYC`) are not direct latency timestamps; they only support averaged inference.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/metrics.json`
This is the main T410 derived-metric catalog, spanning topdown slots/cycles, backend/frontend subcauses, branch effectiveness, MPKI, cache/TLB miss and prefetcher-effectiveness metrics, FP/SVE mix, SMT residency, and bandwidth. It depends on many sibling event files plus other derived metrics, and some formulas reference names not visible in this subset such as `STALL_SLOT_FRONTEND_WITHOUT_MISPRED`, `SVE_PRED_EMPTY_SPEC`, and `SVE_PRED_FULL_SPEC`. Risks are missing-dependency sensitivity, divide-by-zero hazards, and a few group-label oddities (for example L1D/L1I prefetch-effectiveness group names look swapped), so generated metric validation is important.
