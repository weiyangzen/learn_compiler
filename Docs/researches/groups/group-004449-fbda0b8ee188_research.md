## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/tlb.json`
This is the Neoverse V1 TLB event catalog for perf’s arm64 PMU tables, focused on L1/L2 TLB accesses, refills, and page-table walks. Key symbols are the standard `ArchStdEvent` names such as `L1D_TLB_REFILL`, `L2D_TLB`, `DTLB_WALK`, and read/write splits like `L1D_TLB_REFILL_RD`; they depend on shared arm64 event naming rather than local `EventCode`s. Its integration role is to expose V1-specific supported standard events to metric and event selection code; the main risk is semantic misreading because many counters explicitly exclude TLB maintenance, AT instructions, or faulting walks, so miss ratios are not interchangeable with broader “all translation activity” notions.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/brbe.json`
This tiny file declares the Branch Record Buffer Extension exposure for Neoverse V3. The only symbol is `BRB_FILTRATE`, which counts branch records surviving filtering and therefore depends on BRBE support and the common event-name registry for downstream lookup. Its integration value is enabling branch-record observability in perf; risk is low structurally, but study should note that “captured after filtering” is narrower than total branch execution and should not be compared directly to retired/speculative branch counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/bus.json`
This file defines Neoverse V3 external-bus traffic counters. Important symbols are the standard bus events `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, and `BUS_ACCESS_WR`; notably `BUS_CYCLES` is documented as effectively duplicating `CPU_CYCLES`. It integrates as the system-facing traffic slice of the PMU catalog, and the main risk is interpretation: counts are per data beat, include snoops/snoop responses, and are therefore not a simple proxy for instruction-level memory operations.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/exception.json`
This is the Neoverse V3 exception-event table, covering taken exceptions, returns, local faults, and trapped/not-locally-taken cases. Key symbols include `EXC_TAKEN`, `EXC_RETURN`, `EXC_DABORT`, and the trap split family like `EXC_TRAP_DABORT`; they rely on common Arm architectural event semantics. It integrates as the architectural control-flow/fault accounting layer for perf, with the main study risk being locality: several events distinguish “taken locally” from traps routed elsewhere, so totals cannot be naively summed into one generic exception rate.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/fp_operation.json`
This file adds high-level floating-point operation classes for Neoverse V3. Important symbols are `FP_HP_SPEC`, `FP_SP_SPEC`, `FP_DP_SPEC`, plus scalable vs fixed-width aggregate counters `FP_SCALE_OPS_SPEC` and `FP_FIXED_OPS_SPEC`; these are later consumed by the V3 metrics formulas. Its role is to provide precision mix and arithmetic-intensity inputs, and the main risk is scope confusion because these are speculative-operation counters, not retired instructions or exact FLOP counts at the source level.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/general.json`
This mixed catalog combines standard timing events with V3-specific CHI completer-busy counters. Important symbols are `CPU_CYCLES`, `CNT_CYCLES`, and custom events `L2_CHI_CBUSY0` through `L2_CHI_CBUSY3` plus `L2_CHI_CBUSY_MT`, which use explicit `EventCode`s `0x198`–`0x19C`. It integrates as a base timing/general-purpose set and as fabric-pressure observability for L2 CHI responses; the main risks are that the custom CHI events are V3-specific and that `CPU_CYCLES` versus `CNT_CYCLES` represent different clocks, which matters for normalization.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l1d_cache.json`
This is the Neoverse V3 L1 data-cache event catalog, spanning accesses, misses, refills, write-backs, invalidations, prefetch, and source locality. Important symbols include `L1D_CACHE`, `L1D_CACHE_REFILL`, `L1D_CACHE_WB`, `L1D_CACHE_REFILL_INNER`, `L1D_CACHE_REFILL_OUTER`, and demand/prefetch/hardware-prefetch splits; these feed the miss-ratio and MPKI metrics. It integrates as the primary data-cache observability layer, with risk centered on overlapping semantics: some counters count accesses to refill/write buffers and atomics as both read and write, so they do not map cleanly to source-level load/store counts.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l1i_cache.json`
This file defines Neoverse V3 L1 instruction-cache activity, including refills, demand/prefetch/hardware-prefetch accesses, hits, and line-fill-buffer hits. Key symbols include `L1I_CACHE_REFILL`, `L1I_CACHE_HIT_RD`, `L1I_CACHE_HIT_RD_FPRFM`, `L1I_LFB_HIT_RD`, and related prefetch-origin variants; it depends on the shared architectural naming and later metric expressions. Its integration role is frontend memory analysis, and the main risk is fine-grained hit attribution: “cache hit,” “hit on prefetched line,” and “LFB hit while refill is in progress” are distinct events and should not be collapsed without care.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l2_cache.json`
This file exposes Neoverse V3 unified L2 cache counters for accesses, refills, write-backs, invalidations, misses, and prefetch-origin traffic. Important symbols are `L2D_CACHE`, `L2D_CACHE_REFILL`, `L2D_CACHE_WB`, `L2D_CACHE_LMISS_RD`, plus custom `L2D_CACHE_L1HWPRF` and `L2D_CACHE_REFILL_L1HWPRF` with event codes `0x1B8`/`0x1B9`. It integrates as the shared L2 data/instruction cache accounting layer; the main risk is remembering that this “D” namespace is still a unified cache domain, so instruction fetch and translation-related traffic can contribute to some counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/ll_cache.json`
This catalog covers last-level read traffic as seen from Neoverse V3. The important symbols are `LL_CACHE_RD` and `LL_CACHE_MISS_RD`, with semantics conditioned on `CPUECTLR.EXTLLC` choosing external LLC versus L3 interpretation. It integrates as a coarse outer-cache effectiveness signal for metrics, and the main risk is platform dependence: the same event names refer to different physical cache layers depending on system configuration.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/memory.json`
This file defines broader memory and latency events for Neoverse V3, beyond cache/TLB specifics. Key symbols include `MEM_ACCESS`, `REMOTE_ACCESS`, alignment-latency counters, MTE tag-check counters, and outstanding-per-cycle events like `INST_FETCH_PERCYC` and `MEM_ACCESS_RD_PERCYC`. It integrates as the top-level memory-behavior layer and feeds bandwidth/latency-style studies; the main risk is that several counters are “transactions issued” or “outstanding per cycle,” which are not the same thing as completed accesses.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/metrics.json`
This is the main derived-metric file for Neoverse V3, building topdown, cache/TLB, branch, FP, SVE, and mix metrics from other event files. Important symbols are named metrics like `ipc`, `branch_mpki`, `l1d_cache_miss_ratio`, plus synthetic topdown entries exposed via `ArchStdEvent` names such as `backend_bound`, `frontend_bound`, `bad_speculation`, and `retiring`; dependencies span `CPU_CYCLES`, `INST_RETIRED`, cache/TLB events, stall events, and speculative-operation events. It integrates as perf’s higher-level analysis layer, and the main risks are formula validity and denominator safety: many expressions divide by counters that can be zero, and several topdown formulas assume a 10-slot machine width via `10 * CPU_CYCLES`.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/retired.json`
This file defines architecturally retired/committed Neoverse V3 events, especially instruction and branch taxonomy. Key symbols include `INST_RETIRED`, `OP_RETIRED`, `BR_RETIRED`, `BR_MIS_PRED_RETIRED`, and the detailed branch prediction breakdown (`BR_IMMED_PRED_RETIRED`, `BR_RETURN_MIS_PRED_RETIRED`, etc.), which support many branch-effectiveness metrics. Its integration role is the retired-side ground truth against speculative counters; the main study note is that `OP_RETIRED` is micro-op based while most other entries are instruction/branch based, so mixes between them need careful normalization.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/spe.json`
This file declares Statistical Profiling Extension sample pipeline counters for Neoverse V3. Important symbols are `SAMPLE_POP`, `SAMPLE_FEED`, `SAMPLE_FILTRATE`, `SAMPLE_COLLISION`, and sample-type refinements like `SAMPLE_FEED_BR` and `SAMPLE_FEED_LAT`; these depend on SPE sampling support rather than ordinary counting only. It integrates as profiling-sampler observability, and the main risk is interpreting them as workload behavior directly when they actually describe the sample selection/filtering process.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/spec_operation.json`
This is the Neoverse V3 speculative-operation catalog, covering branches, loads/stores, integer/FP/SIMD classes, atomics, barriers, and prefetches. Important symbols include `INST_SPEC`, `OP_SPEC`, `LD_SPEC`, `ST_SPEC`, `DP_SPEC`, `ASE_SPEC`, `VFP_SPEC`, `CRYPTO_SPEC`, and control-flow subsets like `BR_IMMED_SPEC`; these feed operation-mix and bad-speculation metrics. It integrates as the speculative-side execution taxonomy, and the key risk is conflating speculative execution counts with retired instruction behavior, especially for mispredicted or squashed work.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/stall.json`
This file defines Neoverse V3 pipeline stall taxonomy, including cycle-level and slot-level frontend/backend breakdowns plus custom issue-queue stall events. Important symbols are `STALL_FRONTEND`, `STALL_BACKEND`, `STALL_SLOT`, `STALL_BACKEND_MEMBOUND`, `STALL_FRONTEND_FLOW`, `STALL_BACKEND_BUSY`, `STALL_BACKEND_RENAME`, and custom `DISPATCH_STALL_*` events with explicit codes `0x15C`–`0x160`. It integrates directly into the topdown metrics tree; the main risk is overlap and nesting, since several stall counters are subsets of other stall counters and should not be summed indiscriminately.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/sve.json`
This file provides SVE-focused speculative counters for Neoverse V3. Key symbols are `SVE_INST_SPEC`, predicate-state counters (`SVE_PRED_EMPTY_SPEC`, `SVE_PRED_FULL_SPEC`, `SVE_PRED_PARTIAL_SPEC`), first-fault load counters, and mixed SIMD/SVE integer-width counters such as `ASE_SVE_INT8_SPEC`. It integrates into the SVE-effectiveness and arithmetic-mix metrics, and the main risk is taxonomy overlap: some events are SVE-only, while others explicitly merge Advanced SIMD and SVE.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/tlb.json`
This is the richer Neoverse V3 TLB catalog, extending the V1-style base with walk progress, walk size, software-prefetch distinctions, table-update/step counters, and demand-vs-prefetch splits. Important symbols include `DTLB_WALK_PERCYC`, `L1D_TLB_RW`, `DTLB_HWUPD`, `DTLB_STEP`, `DTLB_WALK_LARGE`, and `ITLB_WALK_PRFM`; dependencies include common architectural naming plus downstream metrics that consume the simpler miss/refill counters. Its role is detailed address-translation observability, and the main risk is semantic subtlety: some walk events count faulting walks, some exclude hardware prefetch, and some classify by resulting page size, so cross-event comparisons require reading the exact wording.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/cavium/thunderx2/core-imp-def.json`
This file is effectively a ThunderX2 support/whitelist list of implementation-defined architectural event names. It contains only `ArchStdEvent` references such as `L1D_CACHE_RD`, `BUS_ACCESS_WR`, and `EXC_TRAP_FIQ`, so it depends entirely on shared event definitions elsewhere for actual encoding and meaning. Its integration role is to advertise which optional standard-style events this core implements; the main risk is that there are no local codes or descriptions here, so readers must resolve names externally.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/common-and-microarch.json`
This is the central arm64 event dictionary mapping common and microarchitectural `EventName`s to numeric `EventCode`s and descriptions. It defines the shared namespace used by many per-core JSON files, covering baseline architectural events (`CPU_CYCLES`, `INST_RETIRED`), SPE counters, extended stall/cache/TLB events, SVE/FP classes, and many high-numbered vendor-style common encodings. It integrates as the canonical dependency for `ArchStdEvent` resolution across the subtree; risks are namespace complexity and maintenance drift, because the file mixes standard, extended, and pseudo-common events, includes near-duplicates/aliases, and has several obvious copy-edit inconsistencies that make exact-name matching important.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mm/sys/ddrc.json`
This file defines the basic i.MX8MM DDR controller PMU event set. Key symbols are `imx8mm_ddr.cycles`, `.read_cycles`, `.write_cycles`, `.read`, and `.write`, all bound to `Unit: imx8_ddr` and `Compat: i.MX8MM`. It integrates as the raw counter source for the matching metrics file; the main risk is that the schema is minimal, so byte-rate interpretation depends on external formula assumptions rather than event descriptions alone.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mm/sys/metrics.json`
This file derives DDR byte counts for i.MX8MM from cycle-based DDR events. Important symbols are `imx8mm_ddr_read.all` and `imx8mm_ddr_write.all`, both using `read_cycles`/`write_cycles * 4 * 4` with `ScaleUnit` in KB. It integrates as a simple bandwidth-estimation layer over `ddrc.json`; the main study risk is hard-coded conversion factors, which encode bus-width/beat assumptions that must match the SoC memory interface.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mn/sys/ddrc.json`
This is the i.MX8MN raw DDR event catalog, structurally matching the i.MX8MM file. It exposes `cycles`, `read_cycles`, `write_cycles`, `read`, and `write` under `Unit: imx8_ddr` with `Compat: i.MX8MN`. Its role is to provide the underlying counters for the companion metrics, and the main risk is again that semantics are intentionally sparse and rely on perf-side unit handling.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mn/sys/metrics.json`
This metrics file converts i.MX8MN DDR cycle events into byte counts. The key detail is the different conversion factor from i.MX8MM/i.MX8MQ: `read_cycles * 4 * 2` and `write_cycles * 4 * 2`, implying a narrower assumed data path. It integrates as board/SoC-specific bandwidth estimation, and the main risk is portability: copying formulas across similar i.MX8 parts would silently produce wrong throughput numbers.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mp/sys/ddrc.json`
This file declares the base i.MX8MP DDR controller counters. Important symbols are the usual `imx8mp_ddr.cycles`, `.read_cycles`, `.write_cycles`, `.read`, and `.write` bound to `Unit: imx8_ddr` and `Compat: i.MX8MP`. It integrates as raw DDR PMU exposure, though the more interesting consumer in this subset is the metrics file’s direct AXI-ID filtered expressions rather than these named events.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mp/sys/metrics.json`
This large metrics file exposes i.MX8MP DDR bandwidth by initiator using direct `imx8_ddr0@axid-read/write,...@` perf expressions. Important configuration is the escaped filter syntax (`axi_mask`, `axi_id`) and the many per-master metrics (`a53`, `supermix`, `3d`, `lcdif1`, `vpu1`, `usb1`, etc.), all scaled as KB from raw beat counts. It integrates as a per-IP traffic attribution layer; the main risks are copy/paste maintenance errors and parser fragility, because the strings encode raw PMU syntax rather than symbolic event names.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mq/sys/ddrc.json`
This is the i.MX8MQ basic DDR counter definition file. It exports the same five DDR events as the other i.MX8 families with `Unit: imx8_ddr` and `Compat: i.MX8MQ`. Its role is the raw measurement surface for DDR activity, and the main study note is that the event schema is deliberately uniform across the family.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mq/sys/metrics.json`
This file computes i.MX8MQ aggregate DDR read/write bytes from `read_cycles` and `write_cycles`. Important symbols are `imx8mq_ddr_read.all` and `imx8mq_ddr_write.all`, both using the `* 4 * 4` conversion seen on i.MX8MM. It integrates as a simple derived-bandwidth layer, with the same risk as neighboring files: the formula bakes in data-path assumptions rather than discovering them.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx91/sys/ddrc.json`
This is a minimal i.MX91 DDR controller event catalog. The only symbol is `imx91_ddr.cycles` on `Unit: imx9_ddr` with `Compat: imx91`. It integrates mainly as a device-presence marker in this subset; the interesting work moves to the metrics file, which directly references `imx9_ddr0@ddrc_pm_*@` counters not enumerated here.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx91/sys/metrics.json`
This file derives i.MX91 DDR bandwidth and utilization from raw `ddrc_pm_*` counters. Important symbols are `imx91_bandwidth_usage.lpddr4`, `imx91_ddr_read.all`, and `imx91_ddr_write.all`; the formulas combine multiple PM counters, use `duration_time`, and normalize against `2400 * 1000000 * 2`. It integrates as a board-specific utilization model, and the main risks are formula opacity and sign sensitivity because write bytes are derived by subtracting several counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx93/sys/ddrc.json`
This is the i.MX93 counterpart to the minimal i.MX91 DDR event file. It only declares `imx93_ddr.cycles` under `Unit: imx9_ddr` and `Compat: imx93`. Its integration role is minimal raw registration, with most analytical meaning deferred to metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx93/sys/metrics.json`
This file defines i.MX93 DDR bandwidth/utilization formulas using the same `ddrc_pm_*` style as i.MX91. Important symbols are `imx93_bandwidth_usage.lpddr4x`, `imx93_ddr_read.all`, and `imx93_ddr_write.all`, with normalization against `3733 * 1000000 * 2`. It integrates as SoC/board-specific interpretation logic; main risks are the hard-coded LPDDR rate and the subtraction-based write formula.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx94/sys/ddrc.json`
This file is the i.MX94 raw DDR registration point and only exposes `imx94_ddr.cycles`. It tags the PMU as `Unit: imx9_ddr` with `Compat: imx94`. Its role is mostly to anchor the much larger metrics catalog that uses direct filtered DDR beat counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx94/sys/metrics.json`
This large file maps i.MX94 DDR beat filters to bandwidth and per-master traffic metrics. Important configuration is the `imx9_ddr0@eddrtq_pm_rd_beat_filt*` / `...wr_beat_filt...` syntax with `axi_mask` and `axi_id`; it exposes aggregate bandwidth, all-master totals, and many master-specific metrics for A55 cores, M7/M33, PCIe, NPU, USDHC, USB, PXP, DCIF, and others. It integrates as a detailed memory-attribution layer, and the main risks are maintenance/copy errors and formula auditing difficulty; study should also notice that the `lpddr5` and `lpddr4` bandwidth-usage formulas are textually identical despite different labels.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx95/sys/ddrc.json`
This is the i.MX95 minimal DDR event declaration file. It only defines `imx95_ddr.cycles` on `Unit: imx9_ddr` with `Compat: imx95`. Its integration role is simply registering the PMU family before the extensive filtered metrics layer is applied.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx95/sys/metrics.json`
This is the most extensive DDR attribution file in the subset, defining i.MX95 utilization plus many filtered read/write metrics for cores and subsystems. Important patterns are the `eddrtq_pm_rd_beat_filt*` / `wr_beat_filt` expressions, split metrics such as `imx95_ddr_write.a55_all_1/_2`, `camera_all_*`, and `disp_all_*`, and bandwidth normalization for LPDDR5 vs LPDDR4x. It integrates as a high-granularity DDR traffic map, and the main risks are visible copy/paste defects and consumer complexity: for example the “jpeg encoder read” entry reuses `MetricName: imx95_ddr_read.jpeg_dec`, and several aggregates are intentionally split into multiple metrics that a caller must sum manually.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/branch.json`
This file is the minimal A64FX branch-event exposure. It only advertises `BR_MIS_PRED` and `BR_PRED`, relying on common arm64 encodings for actual meaning. Its integration role is to opt A64FX into standard speculative branch observability; the main study note is that branch analysis in this subset is intentionally sparse unless paired with other A64FX files.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/bus.json`
This file defines A64FX-specific interconnect and memory-domain bus transactions, centered on CMG, Tofu, PCI, and local memory traffic. Important symbols are custom `BUS_READ_TOTAL_*` and `BUS_WRITE_TOTAL_*` events with codes `0x314`–`0x31E`, each explicitly scoped to “measured CMG” paths. It integrates as topology-aware traffic accounting for A64FX’s fabric, and the main risk is that the counters are directional and CMG-relative, so totals depend on which CMG is being measured.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/cache.json`
This is the A64FX cache/TLB catalog, mixing standard `ArchStdEvent` entries with many custom refill, miss-wait, swap, miss-count, and energy events. Important symbols include `L1D_CACHE_REFILL_PRF`, `L1D_CACHE_REFILL_DM`, `L2_MISS_WAIT`, `L2_MISS_COUNT`, `L2D_SWAP_DM`, `L2D_CACHE_SWAP_LOCAL`, and `EA_L2`; dependencies span the common architectural namespace plus A64FX-specific codes. It integrates as the core memory-hierarchy analysis layer, and the main risk is subtle cause taxonomy because refill events are split by demand/software-or-hardware-prefetch/hardware-prefetch and because “wait per cycle” events measure outstanding miss pressure rather than miss count.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/cycle.json`
This file exposes only `CPU_CYCLES` for A64FX. It depends entirely on the common arm64 event registry for code/description and serves as the normalization base for any A64FX metrics built elsewhere. Risk is trivial structurally, but study should remember it provides the timing denominator needed to interpret A64FX custom wait/energy events.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/exception.json`
This is the A64FX exception-event whitelist. It exposes the standard set `EXC_TAKEN`, `EXC_UNDEF`, `EXC_SVC`, `EXC_PABORT`, `EXC_DABORT`, `EXC_IRQ`, `EXC_FIQ`, `EXC_SMC`, and `EXC_HVC`, all via shared architectural names. Its integration role is straightforward exception observability; the main limitation is that it lacks the richer trap/locality taxonomy seen in Neoverse V3.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/instruction.json`
This file defines A64FX instruction/operation classes, combining standard speculative and retired events with many A64FX-specific instruction-shape counters. Important symbols include standard entries like `INST_RETIRED`, `LD_SPEC`, `ASE_SPEC`, `BR_INDIRECT_SPEC` and custom events such as `DCZVA_SPEC`, `FP_MV_SPEC`, `PRD_SPEC`, `IEL_SPEC`, `IREG_SPEC`, `EFFECTIVE_INST_SPEC`, and pre/post-index counters. It integrates as the execution-taxonomy layer for A64FX, and the main risk is naming/description mismatch: several custom `*_SPEC` events are described as “architecturally executed,” so readers must not assume the suffix alone fully defines retirement semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/memory.json`
This file is a single-purpose A64FX memory-energy event catalog. The only symbol is `EA_MEMORY` (`0x3E8`), described as CMG local-memory energy consumption per cycle. It integrates as an energy/efficiency signal rather than a traffic counter, and the main study note is that it needs cycle normalization or workload context to be meaningful.
