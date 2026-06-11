## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/pmc.json`
Purpose: a POWER9 PMU event table for `perf`, mixing branch, stall, memory-source, tablewalk, frequency, transactional, and FLOP completion counters. Key symbols are `EventCode`, `EventName`, and `BriefDescription`; notable entries distinguish marked vs unmarked loads, local/remote/distant page-table sources, and scalar FLOP widths (`PM_1FLOP_CMPL`, `PM_4FLOP_CMPL`, `PM_8FLOP_CMPL`). Integration is by exact name/code matching with POWER9 PMU support in perf. Risks/study notes: semantics are very architecture-specific and several descriptions encode important caveats such as Radix counting only PTE reloads; this file is clearly a subset rather than a complete taxonomy.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/translation.json`
Purpose: another POWER9 event table, focused heavily on instruction/data translation, cache sourcing, LSU/completion behavior, and marked-instruction timing despite the broader filename. Important symbols include many `PM_IPTEG_*`/`PM_DPTEG_*` entries for page-table entry fetch origin, `PM_CMPLU_STALL_*` stall causes, and a few baseline counters such as `PM_CYC`. Integration depends on stable event names because metric/config consumers will reference these strings directly. Risks/study notes: the file mixes translation, cache, stall, and completion concepts, so the filename understates scope; there are visible description typos, which means names/codes are safer than prose when tracing semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/firmware.json`
Purpose: vendor-local exposure of standard RISC-V SBI firmware events for Andes AX45. The only symbol is `ArchStdEvent`, and every entry names a shared firmware event such as `FW_MISALIGNED_LOAD` or `FW_FENCE_I_SENT`. Integration depends on the shared RISC-V SBI firmware definitions elsewhere in the tree to supply real config encodings. Risks/study notes: this file is an alias list, so correctness is entirely in the shared event-name contract rather than local codes.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/instructions.json`
Purpose: AX45 retired-instruction and execution-class event catalog. Important symbols are sequential-ish `EventCode` values and fine-grained `EventName`s covering integer, control-flow, floating-point, and packed/extension-like categories such as `ex9_inst` and `retired_ops`. Integration role is to let perf expose AX45 instruction-mix counters under stable names. Risks/study notes: event naming is concise but vendor-specific, so readers should not assume generic RISC-V meaning for items like `ex9_inst`; there is no local schema explaining whether codes are raw selectors or pre-shifted encodings.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/memory.json`
Purpose: AX45 memory-hierarchy event definitions for ILM/DLM, caches, and writeback activity. Key symbols include split access/miss counters for I-cache and D-cache plus load/store-specific D-cache views (`dcache_load_miss`, `dcache_store_miss`). Integration is straightforward perf PMU naming for cache-analysis workflows. Risks/study notes: the table is small and clean, but users need vendor docs to know whether ILM/DLM are tightly coupled memories, scratchpads, or cache-like structures in a given AX45 integration.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/microarch.json`
Purpose: AX45 microarchitectural stall, uncached-bus, TLB, and branch-mispredict counters. Important symbols include wait-cycle events (`cycle_wait_*`), TLB access/miss counters, and branch prediction failures split by condition and return-target cases. Integration role is to complement the instruction and memory tables with latency/root-cause visibility. Risks/study notes: codes are not monotonic because they appear grouped by functional block; descriptions imply pipeline-stall attribution, but exact overlap between wait-cycle and miss events is not specified here.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/firmware.json`
Purpose: CVA6-local publication of the standard SBI firmware event set. The file only carries `ArchStdEvent` names, so its dependency is the shared RISC-V firmware catalog that assigns config values. Integration role is vendor-directory completeness rather than unique logic. Risks/study notes: any rename in the shared firmware names would silently break this mapping.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/instructions.json`
Purpose: CVA6 retired-instruction event table with a small, ISA-oriented set. Important symbols include load/store retirement, exception paths, branch/call/return retirement, and coarse integer vs floating-point retirement classes. Integration is a compact PMU surface for perf on CVA6 rather than a full pipeline taxonomy. Risks/study notes: there is no cycle counter in this file, so analysis usually needs sibling files or standard counters; descriptions suggest “encountered retired” wording in places, which is less precise than the names.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/memory.json`
Purpose: CVA6 cache/TLB access and miss counters. Key symbols cover L1 I/D cache misses and accesses, D-cache line eviction, and ITLB misses/flushes. Integration role is standard memory profiling for this core family. Risks/study notes: the file has only eight entries, so data-side TLB flushes or richer hierarchy views are absent from the visible subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/microarch.json`
Purpose: CVA6 branch, scoreboard, fetch-empty, and generic pipeline-stall events. Important symbols are `BRANCH_MISPREDICTS`, `MSB_FULL`, `INSTRUCTION_FETCH_EMPTY`, and `PIPELINE_STALL`, which together point at front-end and scheduling pressure. Integration is as the microarchitectural companion to the instruction/memory tables. Risks/study notes: categories are coarse, so they help localization but not fine attribution; `MSB_FULL` assumes readers know CVA6 scoreboard terminology.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/riscv-sbi-firmware.json`
Purpose: the shared canonical definition of RISC-V SBI firmware PMU events, with actual `ConfigCode` values and public descriptions. Important symbols are the `FW_*` event names and 64-bit config codes beginning at `0x8000000000000000`, covering misalignment traps, access traps, timer/IPI, and remote fence/hfence requests. Integration role is foundational: vendor `firmware.json` files reference these names through `ArchStdEvent`. Risks/study notes: this file is the real authority for SBI firmware encodings; any mismatch between these names and vendor alias files would break those directories.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/cycle-and-instruction-count.json`
Purpose: minimal Bullet-07 baseline counters for cycles and retired instructions. Key symbols are `CORE_CLOCK_CYCLES` and `INSTRUCTIONS_RETIRED` with distinct raw event codes. Integration role is to provide the denominator counters needed by higher-level analysis against the sibling instruction/memory/microarch tables. Risks/study notes: only two events are present, so users must compose with other files for anything beyond CPI-like baselines.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/firmware.json`
Purpose: Bullet-07 alias list for the shared SBI firmware events. It uses only `ArchStdEvent` names and therefore depends directly on `riscv-sbi-firmware.json` for encodings and descriptions. Integration is by directory completeness for this SoC/core variant. Risks/study notes: purely declarative; local validation can only check spelling and coverage.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/instruction.json`
Purpose: Bullet-07 instruction-retirement taxonomy spanning exceptions, integer/FP loads and stores, branches, jumps, arithmetic, and FP subtypes. Important symbols are one-hot-looking power-of-two-ish `EventCode`s and explicit retirement names such as `INTEGER_MULTIPLICATION_RETIRED` and `FP_DIV_SQRT_RETIRED`. Integration role is detailed retired-instruction mix profiling on SiFive hardware. Risks/study notes: the encoding pattern suggests bitfield semantics, but the file does not define whether events are mutually exclusive or composable.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/memory.json`
Purpose: Bullet-07 cache and TLB miss table. Key symbols include `ICACHE_MISS`, `DCACHE_MISS`, `DCACHE_RELEASE`, and ITLB/DTLB/UTLB misses, which together describe front-end, data, and translation behavior. Integration is standard perf exposure for memory hierarchy analysis. Risks/study notes: only misses and writeback are exposed here, not accesses, so miss-rate calculations need other counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/microarch.json`
Purpose: Bullet-07 stall/interlock and misprediction table. Important symbols cover address-generation, long-latency, CSR, integer mul/div, FP interlocks, cache blocking, replay, pipeline flush, and branch direction/target mispredictions. Integration role is root-cause analysis for throughput loss beyond raw misses and retired counts. Risks/study notes: these are cycle-like counters in many cases, so combining them naively may double-count overlapping stall conditions.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/watchpoint.json`
Purpose: Bullet-07 watchpoint event exposure. Key symbols are `WATCHPOINT_0` through `WATCHPOINT_7`, each with a distinct code and an identical “action=8” behavioral qualifier in the description. Integration role is specialized debug/trace profiling rather than general performance analysis. Risks/study notes: usefulness depends on external watchpoint configuration; the file itself does not describe how action 8 is programmed.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/cycle-and-instruction-count.json`
Purpose: Bullet-0d baseline cycle and instruction counters, identical in shape to Bullet-07. Key symbols are again `CORE_CLOCK_CYCLES` and `INSTRUCTIONS_RETIRED`. Integration role is denominator support for sibling event groups. Risks/study notes: the reuse suggests a common SiFive event model across Bullet subvariants.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/firmware.json`
Purpose: Bullet-0d alias list for standard SBI firmware events. It depends on the shared `FW_*` definitions for actual config values and descriptions. Integration role is vendor-variant registration only. Risks/study notes: there is no local specialization despite the separate directory.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/instruction.json`
Purpose: Bullet-0d retired-instruction PMU table. Important symbols and coverage match the Bullet-07 instruction file: exceptions, load/store, atomics, control flow, arithmetic, and FP retirement classes. Integration is stable perf naming for this subvariant. Risks/study notes: the near-duplication means study should focus on differences in sibling files, not here.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/memory.json`
Purpose: Bullet-0d cache/TLB miss and release counters. Key symbols mirror Bullet-07: I-cache miss, D-cache miss/release, and ITLB/DTLB/UTLB misses. Integration is standard memory-side profiling. Risks/study notes: no access counters are present, so ratios still need baseline instructions or vendor external knowledge.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/microarch.json`
Purpose: Bullet-0d interlock, blocking, replay, branch-mispredict, and flush events, plus two extra TLB-stall counters. Important symbols include all Bullet-07-style entries and the added `ITLB_MISS_STALL` and `DTLB_MISS_STALL`. Integration role is a slightly richer microarchitectural view than Bullet-07. Risks/study notes: the extra TLB stall events make this variant non-identical; readers should not assume full portability of microarch analyses across Bullet directories.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/watchpoint.json`
Purpose: Bullet-0d watchpoint event exposure, identical in structure to Bullet-07. Key symbols are `WATCHPOINT_0` through `WATCHPOINT_7`, each tied to “action=8”. Integration is specialized debug support inside perf’s PMU event naming. Risks/study notes: semantic meaning is entirely dependent on out-of-band watchpoint setup.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/firmware.json`
Purpose: generic Bullet directory alias list for shared SBI firmware events. Only `ArchStdEvent` names are present, so this file depends on the shared RISC-V firmware catalog. Integration role is the same vendor-surface glue seen in the subvariant directories. Risks/study notes: since this generic directory lacks some sibling files present in `bullet-07`/`bullet-0d`, consumers should not assume identical coverage.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/instruction.json`
Purpose: generic Bullet retired-instruction event table. Important symbols match the other Bullet variants: exception, integer/FP load/store, control flow, arithmetic, and FP subtype retirement events. Integration is standard perf event naming for generic Bullet cores. Risks/study notes: this file appears shared by convention across variants, so differences likely live in additional files rather than here.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/memory.json`
Purpose: generic Bullet memory miss table. Key symbols are the same cache/TLB miss and D-cache release counters used by the subvariant directories. Integration role is core memory profiling. Risks/study notes: limited to misses and writeback; no cycle/instruction baseline file is visible in this directory subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/microarch.json`
Purpose: generic Bullet microarchitectural stall/interlock/mispredict table. Important symbols cover address generation, long latency, CSR, I/D-cache blocking, branch direction/target misprediction, pipeline flush, replay, integer mul/div interlock, and FP interlock. Integration complements the generic instruction/memory files. Risks/study notes: compared with subvariants, this generic file lacks trace or TLB stall extras.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/firmware.json`
Purpose: P550 alias list for SBI firmware events. It uses only shared `FW_*` names and therefore depends on the common RISC-V SBI firmware definition file. Integration role is vendor-directory enablement. Risks/study notes: no P550-specific firmware extensions are visible.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/instruction.json`
Purpose: P550 retired-instruction taxonomy, structurally identical to generic Bullet. Important symbols are the same retirement buckets across exceptions, loads/stores, atomics, control transfers, arithmetic, and FP categories. Integration is stable perf naming on P550 systems. Risks/study notes: sameness with Bullet suggests common PMU programming model, but that is only an observation from these visible tables.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/memory.json`
Purpose: P550 memory and translation event table with more MMU detail than generic Bullet. Important symbols include the usual cache/TLB misses plus `UTLB_HIT`, `PTE_CACHE_MISS`, and `PTE_CACHE_HIT`. Integration role is to expose translation-cache behavior directly in perf. Risks/study notes: hit and miss counters invite ratio metrics, but no local metric file is provided here.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/microarch.json`
Purpose: P550 microarchitectural stall/interlock/mispredict table. Important symbols match the generic Bullet microarch set without the trace or explicit TLB-stall additions seen elsewhere. Integration is as the root-cause companion to P550 instruction and memory profiling. Risks/study notes: because memory.json adds MMU detail but microarch.json does not, translation bottlenecks may need cross-file interpretation.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/cycle-and-instruction-count.json`
Purpose: P650 baseline cycle and retired-instruction counters. Key symbols are `CORE_CLOCK_CYCLES` and `INSTRUCTIONS_RETIRED`, enabling CPI and rate normalization. Integration role is denominator support for the richer sibling event groups. Risks/study notes: same structure as Bullet subvariants points to a shared SiFive schema.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/firmware.json`
Purpose: P650 alias list for standard SBI firmware events. Dependency is the shared `riscv-sbi-firmware.json` catalog for codes and descriptions. Integration is vendor-directory completeness. Risks/study notes: no P650-local firmware additions are visible.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/instruction.json`
Purpose: P650 retired-instruction event table. Important symbols again cover exceptions, integer/FP load/store, atomics, system instructions, control flow, arithmetic, and FP subtypes. Integration is consistent perf naming across SiFive families. Risks/study notes: identical naming across families helps tooling reuse but also means users must rely on directory path for core specificity.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/memory.json`
Purpose: P650 cache and translation event table with the richest SiFive memory subset shown here. Important symbols extend the p550 set with `ITLB_MULTI_HIT` and `DTLB_MULTI_HIT` in addition to UTLB and PTE-cache hit/miss counters. Integration role is detailed MMU/cache profiling on P650. Risks/study notes: multi-hit events imply pathologies not explained locally, so interpretation requires vendor PMU documentation.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/microarch.json`
Purpose: P650 microarchitectural stall/interlock/mispredict table. Important symbols match Bullet-07 plus `TRACE_STALL`, giving some visibility into trace backpressure. Integration complements P650 memory data, especially for replay and blocking analysis. Risks/study notes: translation-heavy issues still require correlating this file with the richer memory.json rather than relying on explicit TLB stall counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/watchpoint.json`
Purpose: P650 watchpoint event definitions. Key symbols are eight numbered watchpoint counters, all qualified by “action=8”. Integration role is hardware debug observability within perf rather than general performance metrics. Risks/study notes: counters are only meaningful when the external watchpoint registers are configured consistently.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/starfive/dubhe-80/common.json`
Purpose: Dubhe-80’s main vendor PMU table, spanning MMU/PTE cache, branch prediction, rename/decode backpressure, DTLB/cache/secondary-cache activity, and L2 prefetch behavior. Important symbols include `ACCESS_MMU_STLB`, `ROB_FLUSH`, `BTB_PREDICTION_MISS`, `REN_*_NORDY`, `LOAD_INS_MISS_DCACHE`, and `L2C_PF_*`, showing a fairly broad out-of-order core model. Integration is as a single “common” catalog rather than split instruction/memory/microarch files. Risks/study notes: descriptions are short and terminology-heavy (`SYNC_DEL_FETCH_G`, `OOD_FLUSH_LS_DEP`), so study should focus on event families and pipeline stages rather than names alone.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/starfive/dubhe-80/firmware.json`
Purpose: Dubhe-80 alias list for shared SBI firmware events. Only `ArchStdEvent` entries are present, so it depends on the common RISC-V firmware catalog. Integration role is standard firmware-event coverage within the vendor directory. Risks/study notes: no local numeric encoding exists here.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/cache.json`
Purpose: legacy T-Head C900 cache/TLB event definitions. Important symbols use zero-padded hex strings and cover L1 I/D accesses and misses, I/D/JTLB misses, and last-level cache read/write access/miss pairs. Integration is perf PMU event naming for an older vendor schema. Risks/study notes: “legacy” and names like `JTLB_MISS` signal nonstandard terminology; readers should be careful not to map these directly onto newer T-Head PMU models.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/firmware.json`
Purpose: C900 legacy alias list for standard SBI firmware events. It depends entirely on the shared `FW_*` catalog for encoded values. Integration role is the same thin firmware bridge seen across RISC-V vendor directories. Risks/study notes: despite the `legacy` directory, the firmware mapping is generic and unchanged.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/instruction.json`
Purpose: legacy C900 instruction and branch event table. Important symbols include branch/jump retirement and misprediction, store and load/store retirement, vector/CSR/sync/FP classes, unaligned access retirement, and system control-flow events like `INST_ECALL` and `INST_LONG_JP`. Integration is a mixed retired-instruction and control-behavior PMU surface. Risks/study notes: event coverage is uneven by design, emphasizing branches and architectural classes rather than a complete ISA mix.

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/microarch.json`
Purpose: legacy C900 pipeline, LSU, branch-prediction, interrupt, and stall counters. Important symbols include LSU speculation failures and queue discards, branch prediction success/failure totals, interrupt acknowledge/off cycles, and stage-specific stall cycles (`IFU_STALLED_CYCLE`, `IDU_STALLED_CYCLE`, `SYNC_STALL`). Integration role is root-cause analysis alongside the cache/instruction tables. Risks/study notes: descriptions carry extra architectural detail in `PublicDescription`; some counters are event counts while others are cycles, so interpretation must respect units.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/basic.json`
Purpose: z10 CPU Measurement Counter Facility base events. Important symbols are `Unit: "CPU-M-CF"` and base `EventName`s for total cycles, instructions, L1I/L1D directory writes, penalty cycles, plus parallel “problem state” variants. Integration is foundational: later s390 metrics and tooling reference these names directly. Risks/study notes: directory writes are effectively cache-miss/source proxies, not generic writes, so they matter semantically in later derived metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/crypto.json`
Purpose: z10 crypto-coprocessor usage counters under `CPU-M-CF`. Important symbols track function counts, busy cycles, blocked function counts, and blocked cycles for PRNG, SHA, DEA, and AES engines. Integration role is accelerator utilization profiling on older IBM Z hardware. Risks/study notes: “blocked” means cross-CPU contention on shared crypto engines, a crucial interpretation detail for performance analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/extended.json`
Purpose: z10 extended cache/TLB/source-location counters. Important symbols add L2/L3/local-memory sourcing distinctions for L1 directory writes, explicit TLB write/miss counters, and `L2C_STORES_SENT`. Integration is as a richer event layer used for memory-topology analysis beyond the basic counters. Risks/study notes: sourcing terminology is topology-specific (`same book`, `remote L2 cache`), so these names are more important than any modern NUMA shorthand.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/basic.json`
Purpose: z13 base `CPU-M-CF` counters, structurally the same as z10 basic. Important symbols remain total/problem-state cycles and instructions plus L1 directory-write and penalty counters. Integration role is to supply the denominator and miss-proxy events used by derived metrics. Risks/study notes: even when unchanged, architecture directories keep per-generation copies, so consumers should not assume cross-generation file reuse.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/crypto.json`
Purpose: z13 crypto engine usage counters for PRNG, SHA, DEA, and AES. Important symbols mirror z10: function counts, busy cycles, blocked counts, and blocked cycles. Integration remains accelerator contention/throughput profiling. Risks/study notes: because names are stable across generations, studies can compare generations, but only within the visible common subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/extended.json`
Purpose: z13’s large extended table for TLB activity, transactional execution, and very detailed cache-line source topology. Important symbols include `DTLB1_*`, `ITLB1_*`, `TLB2_*`, `TX_*`, `L1C_TLB1_MISSES`, and many `L1D_*`/`L1I_*` source-location events spanning chip, node, drawer, and memory. Integration role is to provide the raw events consumed by `transaction.json` metrics. Risks/study notes: the file is dense and naming-heavy; study is easiest by grouping events into TLB, transaction, and source-topology families.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/transaction.json`
Purpose: z13 derived metrics file. Important symbols are `MetricName`/`MetricExpr` formulas such as `cpi`, `prbstate`, `l1mp`, source-percentage metrics (`l2p`, `l3p`, `l4lp`, `l4rp`, `memp`), and TLB estimates, all referencing sibling basic/extended event names. Integration role is higher-level perf metric exposure rather than raw PMU programming. Risks/study notes: expressions assume referenced events exist and denominators are nonzero; unlike z16, there are no `has_event()` guards.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/basic.json`
Purpose: z14 base `CPU-M-CF` counters, reduced in this file to total/problem-state cycles and instructions plus top-level L1 directory write and penalty counters. Important symbols are identical to prior basic files where present. Integration remains foundational for derived metrics. Risks/study notes: fewer basic counters are visible than in z13’s extended ecosystem, so the full model is intentionally spread across files.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/crypto.json`
Purpose: z14 crypto usage counters for PRNG, SHA, DEA, and AES. Important symbols remain function count, busy cycle, blocked function, and blocked cycle groups under `CPU-M-CF`. Integration is hardware-accelerator profiling. Risks/study notes: this file does not yet include ECC; that shows up in later `crypto6` generations.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/extended.json`
Purpose: z14 extended event table with TLB2-centric naming, transactional execution, source-topology counters, decimal execution slots, deflate-related counters, and last-host translation tracking. Important symbols include `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`, `TX_*`, `BCD_DFP_EXECUTION_SLOTS`, `VX_BCD_EXECUTION_SLOTS`, `DECIMAL_INSTRUCTIONS`, and `LAST_HOST_TRANSLATIONS`. Integration role is both raw PMU exposure and backing data for z14 transaction metrics. Risks/study notes: compared with z13, the TLB model shifts from `*1_*` to `*2_*`, so metric portability is generation-specific.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/transaction.json`
Purpose: z14 derived metrics over the basic and extended z14 event names. Important symbols mirror z13’s metric set but substitute z14’s `DTLB2_*`, `ITLB2_*`, and new source-location event names. Integration is perf metric generation. Risks/study notes: formulas still have no explicit guards for missing events or zero denominators, so robustness depends on perf’s runtime handling.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/basic.json`
Purpose: z15 base `CPU-M-CF` counters, matching the z14 visible basic set. Important symbols are total/problem-state cycles and instructions plus L1 directory-write and penalty events. Integration role is unchanged: provide the common base names used by derived metrics. Risks/study notes: the stability of these names across generations is intentional and important for metric continuity.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/crypto6.json`
Purpose: z15 crypto counter table expanded beyond classic AES/SHA/DEA/PRNG to include ECC. Important symbols keep the prior function/cycle/blocked groups and add `ECC_FUNCTION_COUNT`, `ECC_CYCLES_COUNT`, and corresponding blocked counters. Integration is accelerator observability for the sixth crypto facility generation. Risks/study notes: the filename change from `crypto.json` to `crypto6.json` signals a schema/content evolution consumers must account for.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/extended.json`
Purpose: z15 extended table with TLB2, source-topology, transactional execution, decimal, deflate, and related advanced counters. Important symbols mostly track z14, with added deflate counters (`DFLT_ACCESS`, `DFLT_CYCLES`, `DFLT_CC`, `DFLT_CCFINISH`) alongside the same cache-source and transaction families. Integration supports both raw perf events and the z15 transaction metrics. Risks/study notes: this is a broad mixed-purpose table; when studying it, grouping by subsystem is essential.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/transaction.json`
Purpose: z15 derived metric formulas, structurally the same as z14. Important symbols are the same `MetricName`s and `MetricExpr`s for CPI, problem-state ratio, cache-source percentages, finite/infinite CPI estimates, and TLB estimates. Integration is metric-level perf exposure. Risks/study notes: formulas still assume event presence and valid denominators; no conditional guards are present.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/basic.json`
Purpose: z16 base `CPU-M-CF` counters, again providing cycles, instructions, L1 directory writes, L1 penalty cycles, and problem-state variants. Important symbols are stable across the s390 family. Integration role is baseline support for the newer z16 extended and metric files. Risks/study notes: z16’s visible innovations are not here but in extended and PAI files.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/crypto6.json`
Purpose: z16 sixth-generation CPU-measurement crypto counters, including ECC alongside PRNG/SHA/DEA/AES. Important symbols remain grouped as function counts, active cycles, blocked counts, and blocked cycles. Integration is CPU-side accelerator accounting, distinct from the much more granular `PAI-CRYPTO` unit. Risks/study notes: there are now two crypto observability layers on z16, so analysts must distinguish `CPU-M-CF` aggregates from `PAI-CRYPTO` function-level counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/extended.json`
Purpose: z16 extended `CPU-M-CF` table with a redesigned cache-source taxonomy and added accelerator-related counters. Important symbols include `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`, many `DCW_*`/`ICW_*`/`IDCW_*` source events, transaction abort/completion events, deflate counters, `SORTL`, and `NNPA_*` lock/invocation counters. Integration role is raw event supply for the guarded z16 transaction metrics and for broader z16 feature profiling. Risks/study notes: naming changed substantially from z14/z15, so metric translations are not obvious without reading this file.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/pai_crypto.json`
Purpose: z16 `PAI-CRYPTO` function-level cryptographic assist counters. Important symbols are thousands of explicit `EventName`s for instruction/function variants (`KM_*`, `KMC_*`, `KMA_*`, `KDSA_*`, `PCC_*`, `PCKMO_*`, `PRNO_*`) plus `CRYPTO_ALL`, all tagged with `Unit: "PAI-CRYPTO"`. Integration role is much finer-grained than `CPU-M-CF`, exposing specific assist-function completions. Risks/study notes: this file is effectively an ABI catalogue of assist functions; exact names and condition-code semantics matter more than broad categories.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/pai_ext.json`
Purpose: z16 `PAI-EXT` counters for NNPA function-level usage and selected operation conditions. Important symbols include `NNPA_ALL`, per-op counters such as `NNPA_ADD`, `NNPA_CONVOLUTION`, `NNPA_MATMUL_OP`, and condition-like buckets such as `NNPA_SMALLBATCH`, `NNPA_1MFRAME`, and `NNPA_ACCESSEXCEPT`. Integration role is AI-assist observability distinct from generic CPU counters. Risks/study notes: several names are marked reserved or reference “conditions as described in Common Operation,” but that referenced semantic context is not present in this prompt.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/transaction.json`
Purpose: z16 derived metrics file with explicit presence guards. Important symbols are familiar metric names (`transaction`, `cpi`, `l2p`, `memp`, `tlb_miss`, etc.) but expressions now use `if has_event(...) else 0`, and source-percentage formulas reference the new z16 `DCW_*`/`ICW_*` families. Integration role is safer perf metric evaluation across partial event availability. Risks/study notes: this is the first visible s390 transaction file hardened against missing events; it still assumes denominators are meaningful when the event exists.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/basic.json`
Purpose: visible z17 base `CPU-M-CF` counters. Important symbols are the same stable base names for cycles, instructions, L1 directory writes, L1 penalty cycles, and problem-state variants. Integration role is to preserve metric continuity into z17. Risks/study notes: only the basic file is shown, so no conclusions should be drawn here about z17 extended, crypto, or metric differences.
