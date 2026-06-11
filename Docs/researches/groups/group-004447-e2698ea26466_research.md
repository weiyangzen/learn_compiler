## `sources/bpf-next/tools/perf/pmu-events/amd_metrics.py`
Python generator for AMD perf metric JSON: it loads model-specific event tables with `LoadEvents()`, builds nested `MetricGroup` trees (`AmdBr`, `AmdDtlb`, `AmdItlb`, `AmdLdSt`, `Rapl`, `UncoreL3`, etc.), then emits either full metrics or metric-group descriptions through `JsonEncodeMetric*`. Key dependencies are `common_metrics.Cycles` and the `metric` DSL (`Event`, `Metric`, `Select`, `max`, `d_ratio`); risks visible here are model parsing via `_args.model[6:]`, heavy `_zen_model` gating, arithmetic involving `0`/`None` sentinels, and at least one naming oddity (`Fused()` returns group name `lpm_br_cond`, likely inconsistent with `lpm_br_fused` metrics).

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/branch.json`
Minimal architectural branch event catalog for AmpereOne, exposing only `ArchStdEvent` aliases like `BR_IMMED_SPEC`, `BR_RETURN_SPEC`, `BR_INDIRECT_SPEC`, `BR_MIS_PRED`, and `BR_PRED`. It depends on perf’s ARM architectural-event mapping rather than vendor encodings; study note: any finer branch analysis must come from metrics or implementation-defined files, not this file.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/bus.json`
Architectural bus/clock event list for AmpereOne, including `CPU_CYCLES`, `BUS_CYCLES`, read/write/sharedness classes, `BUS_ACCESS`, and `CNT_CYCLES`. It feeds generic utilization formulas in metrics; risk is semantic overlap between `CPU_CYCLES` and `CNT_CYCLES`, which requires knowing perf’s exact PMU alias handling.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/cache.json`
Architectural cache/TLB event registry plus a few errata annotations, covering L1/L2 cache access/refill/writeback, TLB refill/access, walk counts, and local miss events like `L1D_CACHE_LMISS_RD`. Integration is direct into perf JSON ingestion and later metric expressions; main risk is `L1D_CACHE_INVAL` being explicitly tagged with `Errata AC03_CPU_41`, so downstream consumers should not treat it as unqualified truth.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/core-imp-def.json`
Large implementation-defined AmpereOne PMU catalog: branch predictor internals (`BPU_*`), frontend/decode stalls (`ICF_*`, `IDR_STALL_*`), issue/execute counters (`IXU_*`, `FSU_*`), LSU/TLB/MMU events, and cache-pipeline diagnostics. This file is the vendor-specific dependency backing many `metrics.json` formulas; visible risks are documentation inconsistencies/duplication in descriptions and the absence of grouping, which makes cross-referencing event families manual.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/exception.json`
Architectural exception event set for AmpereOne, exposing trap classes and exception entry/return counters. It integrates as a plain alias table; no custom encoding risk is visible beyond the fact that there are no implementation-defined exception refinements here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/instruction.json`
Instruction/operation event table mixing architectural instruction classes with one custom `NOP_SPEC` event (`0x100`). It is a core dependency for operation-mix and IPC-style metrics; study note: `INST_SPEC`, `OP_SPEC`, and `OP_RETIRED` have different semantic levels, so formulas need care when mixing instruction and micro-op domains.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/intrinsic.json`
Short architectural exclusives/intrinsics list for `LDREX`/`STREX` speculation outcomes. Integration role is narrow: it enables lock-free/atomic instruction profiling without vendor-specific encodings.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/memory.json`
Architectural memory-access and alignment-latency catalog with an errata tag on `LD_RETIRED` (`AC03_CPU_52`). It backs cache/TLB/utilization metrics; visible risk is that even a seemingly foundational retired-load counter is flagged as unreliable on this core.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/metrics.json`
Derived metric library for AmpereOne: cache miss ratios/MPKI, operation mix, IPC/MIPS, stall rates, and a topdown-style hierarchy (`backend_bound`, `frontend_bound`, `retired_fraction`, `slots_lost_misspeculation_fraction`, L2/L3/L4 breakdowns). Dependencies span architectural events and `core-imp-def` events; visible risks are inconsistent `ScaleUnit` conventions, formulas that rely on errata-affected stall events, a semicolon embedded in `MetricName` (`Miss_Ratio;l1d_cache_read_miss`), and unit mixing in some topdown expressions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/pipeline.json`
Architectural pipeline stall aliases, with `STALL_FRONTEND`, `STALL`, and `STALL_SLOT_FRONTEND` explicitly marked by `Errata AC03_CPU_29`. This file feeds topdown/stall metrics, but the errata note is the key risk: direct use of raw frontend stall counters is discouraged even inside this tree.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/spe.json`
Small architectural SPE sampling-event list (`SAMPLE_POP`, `SAMPLE_FEED`, `SAMPLE_FILTRATE`, `SAMPLE_COLLISION`). Integration is straightforward perf alias exposure; no local metric or vendor extension depends on it in the provided subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/branch.json`
AmpereOneX branch file extends the architectural branch aliases with many retired-branch breakdown events (`BR_SKIP_RETIRED`, `BR_IMMED_TAKEN_RETIRED`, prediction/misprediction subclasses, and `BRB_FILTRATE`). It materially improves branch attribution versus AmpereOne; study note: vendor branch-retire granularity here can support richer metrics even though none are defined in this file.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/bus.json`
Reduced architectural bus/clock event set for AmpereOneX: `CPU_CYCLES`, `BUS_CYCLES`, read/write bus accesses, `BUS_ACCESS`, and `CNT_CYCLES`. Compared with AmpereOne it omits sharedness/access-type refinements, so metrics here can compute utilization but not bus traffic mix.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/cache.json`
Expanded AmpereOneX cache/TLB catalog: standard cache/TLB events plus demand/prefetch breakdowns (`L1D_CACHE_RW`, `L1D_CACHE_PRFM`, `L1D_CACHE_REFILL_PRFM`), TLB read/write splits, custom `L1D_TLB_MISS`, and prefetch training counters. It directly underpins extra cache metrics in `metrics.json`; visible risks are the errata tag on `L1D_CACHE_INVAL` and configuration/semantic complexity around prefetch-vs-demand counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/core-imp-def.json`
Implementation-defined AmpereOneX PMU catalog, broadly similar to AmpereOne but with some text cleanup and extra events like `GPC_CPM_TRIGGER` and `MSC_ETM_COMMIT_STALL`. It is the vendor event backbone for topdown, stall, branch-flush, and execution-pipe metrics; risk remains high manual cross-reference cost, plus minor wording inconsistencies (`Preditable`, duplicated descriptions).

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/exception.json`
Architectural exception list for AmpereOneX, identical to AmpereOne plus `EXC_SMC`. This means the exception surface is slightly richer for secure monitor activity, but still purely alias-based.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/instruction.json`
Instruction table for AmpereOneX mixes architectural retirement/speculation events with implementation-defined refinements: `ASE_SCALAR_SPEC`, `ASE_VECTOR_SPEC`, `CSDB_SPEC`, and several `ICF_PREFETCH_*` drop/dispatched counters. These new symbols enable vector/scalar mix and prefetch-efficiency analysis; study note: unlike AmpereOne, `OP_SPEC` is present as an architectural alias here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/intrinsic.json`
Same narrow architectural exclusive-load/store speculation set as AmpereOne. It exists mainly for consistency of per-core event coverage.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/memory.json`
Memory event list for AmpereOneX, slimmer than AmpereOne and adding custom `BPU_FLUSH_MEM_FAULT`. The main visible risk is again errata on `LD_RETIRED` (`AC04_CPU_21`), which affects any load-retirement-based study.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/metrics.json`
AmpereOneX metric library largely mirrors AmpereOne but adds cache demand/prefetch mix metrics and ASE scalar/vector mix metrics. Dependencies span architectural events, extra cache events, and implementation-defined stall/issue counters; risks include persistent scale-unit inconsistency (`100percent` strings versus raw ratios), topdown formulas that assume exact slot semantics, and a visible dependency on custom TLB stall events defined outside the architectural pipeline aliases.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/mmu.json`
Dedicated MMU event catalog for AmpereOneX covering OTB allocation, translation cache hits by stage/level, walk-cache lookup/refill, and walk faults/steps for data and instruction sides. It is richer than the older inline MMU subset in `core-imp-def`; the main schema risk is repeated misspelling of `PublicDescription` as `PublicDescrition`, which may drop metadata if parsers require exact keys.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/pipeline.json`
Pipeline file includes architectural stall aliases plus custom `STALL_FRONTEND_TLB` and `STALL_BACKEND_TLB`, which are required by several AmpereOneX metrics. Frontend-related architectural stall aliases still carry the old errata tag, so derived topdown metrics partly rest on known-problematic raw counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/spe.json`
Architectural SPE sampling aliases, same set as AmpereOne. It is an event-availability declaration rather than a logic-bearing file.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/branch.json`
Emag branch event file mostly uses architectural aliases and adds short descriptions for `BR_MIS_PRED` and `BR_PRED`. It is intentionally minimal; deeper branch analysis must come from custom events elsewhere, but none are present in this directory.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/bus.json`
Architectural bus-access mix for Emag without cycle counters. That means bus traffic classification is available, but direct bus-utilization metrics would need another clock source.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/cache.json`
Emag cache/TLB file combines standard cache/TLB aliases with several custom TLB, BTB, prefetch, and page-walk-cache-hit events. It gives a more implementation-specific memory hierarchy view than the newer AmpereOne files; study note: `L2D_TLB_ACCESS` and `L2I_TLB_ACCESS` are vendor encodings rather than `ArchStdEvent`s.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/clock.json`
Clock file declares `CPU_CYCLES` plus custom clock-gating and wait-state counters (`FSU_CLOCK_OFF_CYCLES`, `Wait_CYCLES`). It is useful for utilization/idle studies, but there is no accompanying metrics file here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/exception.json`
Plain architectural exception alias list for Emag. Integration is passive; no vendor-specific exception taxonomy is exposed.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/instruction.json`
Instruction file mixes standard spec/retired categories with some higher-quality descriptions on `BR_RETIRED` and `BR_MIS_PRED_RETIRED`, plus a custom `NOP_SPEC`. It supports conventional IPC/operation-mix analysis, though Emag lacks the richer `OP_SPEC`/`OP_RETIRED` topdown-oriented counters seen on later Ampere cores.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/intrinsic.json`
Minimal exclusive access speculation aliases for Emag. No custom semantics are attached.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/memory.json`
Simple Emag memory-access table: read/write/unaligned categories and `MEMORY_ERROR`. It exposes baseline memory behavior but no latency or checked-access variants.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/pipeline.json`
Implementation-defined Emag pipeline non-issue/stall counters by frontend/dispatch/pipe (`DECODE_STALL`, `DISPATCH_STALL`, `IXA_STALL`, `BX_STALL`, etc.). This is useful for manual bottleneck study, but there is no formal derived metric layer in the provided subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cmn/sys/cmn.json`
Uncore ARM CMN system PMU event table keyed by `EventidCode`, `NodeType`, `Unit: arm_cmn`, and `Compat` regexes for supported CMN revisions. It defines HN-F, RN-I, SBSX, and HN-I level events used for cache, bandwidth, and retry diagnostics; key study note is that these are fabric-node events, not core PMU events.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cmn/sys/metric.json`
Derived metrics over CMN uncore events: SLC miss rate, HN-F and MC retry rates, snoop-filter hit rate, and bandwidth formulas using flit counts and `duration_time`. Dependencies are the `arm_cmn` unit events from `cmn.json`; risk is that formulas assume fixed 32-byte flits and a matching CMN unit instance naming model.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a34/branch.json`
Very small Cortex-A34 branch file with only `BR_MIS_PRED`, `BR_PRED`, and `BR_INDIRECT_SPEC`. It exposes the minimal branch surface expected for generic perf tooling.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a34/bus.json`
Basic A34 bus/clock alias list: `CPU_CYCLES`, `BUS_ACCESS`, `BUS_CYCLES`, and read/write bus access. Suitable for simple cycle-normalized traffic ratios only.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a34/cache.json`
A34 cache file contains only baseline architectural L1/L2 refill/access/writeback aliases. No TLB access counts or local miss refinements are exposed, so derived memory-hierarchy studies stay coarse.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a34/exception.json`
Minimal A34 exception file containing only `EXC_TAKEN`, `MEMORY_ERROR`, `EXC_IRQ`, and `EXC_FIQ`. It is notably sparser than newer ARM cores’ exception catalogs.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a34/instruction.json`
Retirement-focused A34 instruction file: load/store/instruction retired, exception return, context/PC writes, and immediate/return branches retired. It lacks speculative-class counters, so instruction-mix work is limited.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a34/memory.json`
A34 memory file is minimal, exposing only `UNALIGNED_LDST_RETIRED` and `MEM_ACCESS`. Integration role is narrow: basic alignment-fault and access-volume observation.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a35/branch.json`
A35 branch coverage is the same minimal trio as A34. It supports basic branch prediction studies but not subtyping.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a35/bus.json`
A35 bus aliases mirror A34. No custom bus events or metrics are visible.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a35/cache.json`
A35 cache hierarchy aliases match A34’s compact set. It is enough for refill/access ratios, but not for per-read/write or TLB-walk detail.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a35/exception.json`
Small A35 exception alias set: taken exceptions, memory error, IRQ, and FIQ. Same coarse granularity as A34.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a35/instruction.json`
A35 extends the A34 retirement list with speculative instruction-class counters (`INST_SPEC`, `DP_SPEC`, `ASE_SPEC`, `VFP_SPEC`, `CRYPTO_SPEC`). That makes simple operation-mix metrics possible even though no `metrics.json` is provided here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a35/memory.json`
Like A34, only `UNALIGNED_LDST_RETIRED` and `MEM_ACCESS` are present. Memory analysis remains high-level.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/branch.json`
Cortex-A510 branch file mixes architectural aliases with rich custom branch predictor counters for conditional/indirect/return prediction and address-vs-condition mispredicts. It supports fine-grained branch diagnosis; note the descriptions explicitly mention MMU-off behavior, which matters for interpretation.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/bus.json`
Basic A510 bus aliases (`CPU_CYCLES`, `BUS_ACCESS`, `BUS_CYCLES`, read/write). This is the clock/traffic base for any downstream ratios.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/cache.json`
Large A510 cache/TLB file with standard L1/L2/L3/LL cache and walk events plus custom prefetch, write-streaming, stash-drop, and stage-2 TLB-cache counters. It is configuration-sensitive in several descriptions, so study notes must distinguish per-complex/private-cache modes from universally available events.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/exception.json`
Compact exception alias set for A510: taken exception, memory error, IRQ, FIQ. No trap-class detail beyond the architectural minimum shown here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/instruction.json`
Broad A510 instruction table spanning retire/speculate counts, micro-op-like `OP_*`, branch retire, general instruction mix, and SVE/FP subtype counters (`SVE_INST_*`, `FP_HP/SP/DP_SPEC`, `ASE_SVE_INT*`). It is a rich source for custom metric work even though no local metrics file is included.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/memory.json`
A510 memory file exposes access/read/write, remote read, alignment latency, and checked-access events. It is more complete than older little cores and supports both bandwidth and protection-check studies.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/pipeline.json`
Pipeline file combines architectural stall aliases with detailed frontend/backend stall-cause counters (`STALL_FRONTEND_CACHE/TLB/PDERR`, various interlock and load/store/TLB hazards, slot-loss counter). It is well-suited for topdown-style custom analysis; visible risk is semantic complexity around whether counts are cycles or slots.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/trace.json`
Trace/control event alias file for TRB wrap/trigger, ETM outputs, and CTI trigger outputs. Integration role is debugging/trace observability rather than performance-rate metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/branch.json`
Cortex-A53 branch file is mostly custom rather than architectural: `BR_COND`, several indirect-branch mispredict flavors, plus `BR_INDIRECT_SPEC`. It suggests older PMU support where explicit encodings are preferred over broad `ArchStdEvent` coverage.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/bus.json`
Very small A53 bus file exposing only read/write bus access. There is no `CPU_CYCLES` entry here, so any rate normalization must come from another file or generic perf events.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/cache.json`
A53 cache file is entirely custom and small: prefetch linefills/drops, read-allocate mode, and external snoops. It complements rather than replaces standard architectural cache aliases, which are not present in this subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/memory.json`
Two custom external-memory request counters (`EXT_MEM_REQ`, `EXT_MEM_REQ_NC`) expose off-core traffic and non-cacheable demand. This is a narrow but useful bandwidth/placement view.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/other.json`
Miscellaneous A53 file grouping IRQ/FIQ and custom error/predecode counters (`PRE_DECODE_ERR`, `L1I_CACHE_ERR`, `L1D_CACHE_ERR`, `TLB_ERR`). Integration role is exception/error observability; file naming (`other.json`) means consumers need to know nonstandard category placement.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/pipeline.json`
A53 pipeline diagnostics focus on store-buffer-full and frontend/backend dependency stalls (`IC_DEP_STALL`, `IUTLB_DEP_STALL`, `AGU_DEP_STALL`, SIMD/load/store dependency stalls). These are manual-analysis counters rather than a formal metric hierarchy.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/branch.json`
A55 branch file combines architectural aliases with detailed conditional/indirect/return predictor counters, similar in spirit to A510. It is good for branch behavior decomposition; descriptions repeatedly note MMU-disabled behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/bus.json`
Basic bus/cycle alias table for A55. No custom bus semantics beyond generic access and cycle counts.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/cache.json`
Rich A55 cache/TLB hierarchy file with standard events plus prefetch refill, write-streaming, and multi-level TLB walk/IPA-cache counters. Several descriptions contain `+//0` formatting artifacts, which is a visible metadata-quality risk if these strings are surfaced directly in tooling.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/exception.json`
Exception aliases plus a custom `PREDECODE_ERROR` counter. This gives slightly more frontend fault visibility than the minimal exception-only files.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/instruction.json`
A55 instruction file includes both retire and speculative class counters, sufficient for IPC, branch-retire, and operation-mix analysis. It lacks `OP_SPEC`/`OP_RETIRED`, so it is less suited to micro-op topdown work than A510/A710.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/memory.json`
Memory file exposes unaligned, generic, remote-read, and read/write access counts. No latency or checked-access variants are present.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/pipeline.json`
A55 pipeline diagnostics cover architectural frontend/backend stalls plus detailed cache/TLB/interlock/load/store hazard counters. It is a cycle-oriented bottleneck map; no slot-level stall events are visible here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a57-a72/branch.json`
Shared branch alias file for Cortex-A57 and A72, limited to generic architectural branch prediction/speculation counters. The shared directory signals identical perf event exposure for these two cores within this subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a57-a72/bus.json`
Shared A57/A72 bus file with cycle count and full bus access taxonomy including sharedness/peripheral distinctions. It supports broader traffic characterization than smaller-core files.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a57-a72/cache.json`
Shared A57/A72 cache file provides detailed L1/L2 read/write/refill/writeback/invalidate aliases. It stays architectural only; there are no custom walk-cache or prefetch counters in this file.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a57-a72/exception.json`
Broad shared exception alias surface including undef/SVC/abort/IRQ/FIQ/SMC/HVC and trapped-exception forms. It is much more complete than the small-core exception files.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a57-a72/instruction.json`
Shared instruction file emphasizes speculative classes (`LDREX`, `STREX`, load/store/data/FP/crypto/barrier). It is strong for instruction-mix analysis but does not include `OP_SPEC`-style counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a57-a72/memory.json`
Simple shared memory access/unaligned speculation list for A57/A72. It exposes volume and alignment behavior but not latency.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/branch.json`
A65-E1 branch file is minimal and purely architectural (`BR_MIS_PRED`, `BR_PRED`, `BR_IMMED_SPEC`, `BR_RETURN_SPEC`, `BR_INDIRECT_SPEC`). More specific branch diagnosis appears in sibling `dpu.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/bus.json`
Basic cycle and bus access aliases for A65-E1. Nothing vendor-specific is exposed here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/cache.json`
Extensive A65-E1 cache/TLB file: standard cache hierarchy aliases plus custom prefetch line-fill, write-stream mode, multi-level TLB walk/IPA cache, and unattributable coherency-request effects (`*_UNATT`). It is configuration-sensitive and detailed; study note: unattributable events indicate external requestors causing cache activity, which is valuable for system-level interference analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/dpu.json`
A65-E1 DPU-specific event file exposes conditional/indirect branch mispredict retire and memory-error provenance by IFU/DCU/TLB. It complements the generic branch/exception files with unit-local failure attribution.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/exception.json`
Minimal A65-E1 exception alias list: taken exception, memory error, IRQ, FIQ. Detailed error provenance is offloaded to `dpu.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/ifu.json`
Frontend-heavy IFU event catalog for A65-E1: I-cache/TLB miss wait, micro-predictor hits/misses/corrections, thread arbitration, idle transitions, under-miss behavior, and instruction pushes. It suggests a multithread-aware frontend pipeline; risk is that these counters are specialized and require unit-level architectural knowledge to interpret correctly.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/instruction.json`
Instruction file mixes standard retire/speculate counters with custom `DPU_BR_COND_RETIRED`. It supports general instruction mix plus a small amount of branch subtype retirement detail.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/memory.json`
Memory file includes standard access/unaligned counters and custom BIU external memory request counters (`BIU_EXT_MEM_REQ`, `_NC`). It spans both core-side and external-memory visibility.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/pipeline.json`
Very small pipeline file exposing only `STALL_FRONTEND` and `STALL_BACKEND`. Detailed pipeline diagnosis must therefore come from `ifu.json`/`dpu.json`, not this category file.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a710/branch.json`
A710 branch file is purely architectural and minimal. Branch subtype detail is not exposed here despite the otherwise rich A710 event surface.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a710/bus.json`
Basic A710 bus/clock aliases, including `CNT_CYCLES`. It provides the normalization base for any custom ratios.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a710/cache.json`
Large architectural cache/TLB hierarchy for A710 with L1/L2/L3/LL levels, read/write/refill/writeback/invalidate splits, TLB RD/WR, and local miss events. It is rich but still alias-based, so no custom prefetch or walk-cache events are defined here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a710/exception.json`
Comprehensive A710 exception alias list including all common synchronous/asynchronous and trapped forms. It matches the broader exception surface expected for higher-end cores.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a710/instruction.json`
Very broad A710 instruction/event-mix file: retire/speculate, `OP_*`, load/store/data/FP/crypto/barrier, exclusives, and extensive SVE predicate/value subtype counters. It is the main raw-material file for advanced throughput and vectorization studies.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a710/memory.json`
A710 memory file exposes generic/remote access, alignment latency, and checked-access events. It is sufficiently rich for both bandwidth and memory-protection/align-cost analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a710/pipeline.json`
A710 pipeline aliases include the standard stall family plus `STALL_BACKEND_MEM`. There are no finer-grained custom stall causes in this subset, so topdown decomposition would need external metric definitions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a710/trace.json`
Trace/control alias file for TRB and CTI/trace outputs. It is for observability plumbing rather than performance math.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/branch.json`
Small A73 branch file: `BR_MIS_PRED`, `BR_PRED`, `BR_INDIRECT_SPEC`. Deeper branch diagnostics live elsewhere or are unavailable in this subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/bus.json`
A73 bus file includes cycles and sharedness/peripheral bus-access classifications but omits explicit read/write access aliases. It supports bus mix analysis more than classic bandwidth math.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/cache.json`
A73 cache/TLB file blends architectural aliases with custom instruction RAM access counters and unified-TLB/page-walk style events. It gives a more unit-internal view than later generic-only ARM files.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/etm.json`
Two custom ETM external-output events. Integration is trace/debug only.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/exception.json`
Sparse A73 exception file exposing `EXC_TAKEN`, `EXC_HVC`, and custom `EXC_TRAP_HYP`. It focuses on hypervisor-facing exception behavior rather than full exception taxonomy.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/instruction.json`
A73 instruction file provides common retire/speculate classes, but is missing some exclusives present on neighboring cores (`STREX_PASS_SPEC` absent). It is enough for basic operation mix and barrier profiling.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/memory.json`
Very small A73 memory file with generic access and unaligned-LDST speculation only. No remote, read/write split, or latency counters are shown.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/mmu.json`
Custom A73 MMU file counts duration of translation table walks by stage and requester (`LSU`, instruction side, preload, CP15). These are latency-accumulation counters rather than simple event counts, so unit interpretation matters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/pipeline.json`
A73 pipeline diagnostics are custom duration-style fullness/stall counters (`LF_STALL`, `PTW_STALL`, issue-queue full events). They are good for queue-pressure analysis but not standardized topdown formulas.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/branch.json`
A75 branch file is minimal: mispredict, predict, and indirect-speculation aliases. Branch subtype analysis is not expanded here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/bus.json`
Standard A75 bus/cycle alias set with read/write access. Straightforward normalization source for any custom studies.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/cache.json`
A75 cache file mixes a rich architectural hierarchy with custom instruction-RAM and preload-TLB access/walk counters. It supports both cache-miss and prefetch/TLB behavior analysis; study note: several events are specifically about preload/MMU prefetcher activity.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/etm.json`
ETM output counters identical in role to A73’s file. These are trace hooks, not performance aggregates.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/exception.json`
A75 exception file includes `EXC_TAKEN`, `EXC_UNDEF`, `EXC_HVC`, plus a detailed `EXC_TRAP_HYP` custom event. The description explicitly notes EL-access restrictions, which matters for visibility.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/instruction.json`
A75 instruction file covers common retire/speculate classes, exclusives, load/store/data/FP/crypto/barrier instructions, but no `OP_*` counters. It is suited to instruction-mix profiling rather than slot-based topdown work.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/memory.json`
A75 memory file exposes generic/remote/read/write access plus unaligned-LDST speculation. It is slightly richer than A73’s memory view.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/mmu.json`
A75 MMU duration counters mirror A73’s categories with a bit more descriptive detail and explicit EL-visibility caveats for stage-specific events. These counters measure walk time, not walk count.


