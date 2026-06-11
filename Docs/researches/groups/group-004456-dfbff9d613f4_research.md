## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/crypto6.json`
- Purpose and symbols: z17 `CPU-M-CF` PMU event table for crypto-related counters with `EventCode` 64-83. It adds grouped function/cycle/blocked-function/blocked-cycle counters for `PRNG`, `SHA`, `DEA`, `AES`, and `ECC`, with stable symbolic names such as `ECC_CYCLES_COUNT`.
- Dependencies and integration: This is declarative input for `perf` PMU event loading; downstream metric files or CLI users depend on exact `EventName` strings and numeric `EventCode` values matching z17 hardware.
- Risks and study notes: Naming is mostly regular but ECC uses `_COUNT` suffixes while older families use plain `*_FUNCTIONS`/`*_CYCLES`; that asymmetry matters if metrics are shared across generations. Public descriptions also encode resource-sharing semantics, especially “blocked” counters, which are useful for studying accelerator contention rather than pure crypto throughput.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/extended.json`
- Purpose and symbols: Extended z17 `CPU-M-CF` event catalog spanning TLB activity, cache-source attribution, transactional execution, branch prediction, decimal/vector execution, deflate, NNPA, and SMT diagnostics. Important symbols include `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`, `TX_*`, `DFLT*`, `NNPA_*`, and `MT_DIAG_CYCLES_*`.
- Dependencies and integration: `transaction.json` directly depends on several names here, especially `TX_*`, `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`, and the cache-source counters (`DCW_*`, `ICW_*`, `IDCW_*`). The file also extends perf’s event namespace for z17-specific analysis beyond generic cycle/instruction counts.
- Risks and study notes: The file mixes several hardware domains in one namespace, so typo-level drift in event names would break metric expressions silently. Cache-source events are fine-grained and semantically dense; study them as a hierarchy of source locations and intervention modes. Some NNPA/PLO-related names (`NNPA_COMPL_LOCK`, `NNPA_RETRY_LOCK`) describe lock operations rather than neural ops, so the prefix is not a reliable semantic classifier.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/pai_crypto.json`
- Purpose and symbols: Large z17 `PAI-CRYPTO` event map for Processor Activity Instrumentation crypto functions, with `EventCode` 4096-4268. It enumerates per-instruction/per-algorithm outcomes for `KM`, `KMC`, `KMA`, `KMF`, `KMCTR`, `KMO`, `KIMD`, `KLMD`, `KMAC`, `PCC`, `PRNO`, `KDSA`, and `PCKMO`.
- Dependencies and integration: Perf depends on exact `Unit: "PAI-CRYPTO"` plus the symbolic names to expose accelerator-function counters distinct from `CPU-M-CF` counters. The table is effectively a schema for mapping IBM crypto instruction/function variants to perf event names.
- Risks and study notes: This file is highly ABI-like: a wrong code/name pairing would mislabel hardware counts without obvious runtime failure. There are reserved slots (`IBM_RESERVED_*`) and mixed completion semantics (`CC=0`, `CC=0 or CC=2`, or no CC clause), so study the `PublicDescription` text carefully before comparing counters across instruction families.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/pai_ext.json`
- Purpose and symbols: `PAI-EXT` event table for z17 neural-network processing assist counters, starting with aggregate `NNPA_ALL` and then per-operation counters such as `NNPA_ADD`, `NNPA_CONVOLUTION`, `NNPA_MATMUL_OP`, `NNPA_GELU`, `NNPA_REDUCE`.
- Dependencies and integration: This complements the `CPU-M-CF` NNPA lock/usage counters in `extended.json` by exposing function-level PAI counters on a separate unit. Perf must preserve these exact `EventName` values for users correlating AI accelerator usage with core-side events.
- Risks and study notes: Several counters are opaque condition buckets (`NNPA_SMALLBATCH`, `NNPA_LARGEDIM`, `NNPA_1MFRAME`, etc.) whose meaning is deferred to “Principles of Operation”; visible JSON alone does not define the triggering predicates. One reserved entry (`NNPA_IBM_RESERVED_9`) signals that the numeric space is not fully stable from a semantic point of view.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/transaction.json`
- Purpose and symbols: Metric definitions for z17 transactions, CPI, cache-source percentages, and TLB-derived estimates. Important symbols are `MetricName`, `MetricExpr`, and conditional guards like `if has_event(...) else 0`.
- Dependencies and integration: Expressions consume baseline events (`CPU_CYCLES`, `INSTRUCTIONS`, `L1*`) plus z17 extended events (`TX_*`, `DCW_*`, `ICW_*`, `IDCW_*`, `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`). This file is the visible bridge from raw event tables to user-facing derived metrics in perf.
- Risks and study notes: `has_event` guards reduce hard failures when a platform lacks an event, but they do not prevent divide-by-zero if denominator events exist and count zero. The cache-source metrics encode a source taxonomy specific to z17 naming, so they are not portable to older s390 files. `finite_cpi`, `est_cpi`, and `tlb_*` are estimators, not direct hardware measures.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/basic.json`
- Purpose and symbols: Baseline z196 `CPU-M-CF` event table defining core counts for cycles, instructions, L1 I/D directory writes and penalty cycles, plus problem-state variants under event codes 32-37.
- Dependencies and integration: Other z196 metrics or tooling can rely on these canonical names (`CPU_CYCLES`, `INSTRUCTIONS`, `L1I_DIR_WRITES`, `PROBLEM_STATE_INSTRUCTIONS`) as the minimum event vocabulary for this CPU family.
- Risks and study notes: The separation between total and problem-state counters is explicit and useful for privilege-level analysis. The file is small but foundational; any rename would cascade into metric breakage across the family.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/crypto.json`
- Purpose and symbols: z196 crypto `CPU-M-CF` table for `PRNG`, `SHA`, `DEA`, and `AES`, each with function, cycle, blocked-function, and blocked-cycle counters.
- Dependencies and integration: It shares the same structural pattern as later s390 crypto files, letting perf present comparable crypto accelerator activity on older hardware, but without z17’s ECC additions.
- Risks and study notes: Cross-generation comparison must account for missing newer symbols; metric authors cannot assume `ECC_*` or other z17-era extensions exist here. “Blocked” counters again measure contention and access latency, not successful operation count.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/extended.json`
- Purpose and symbols: z196 extended event catalog focused on TLB activity and cache-source attribution across L2/L3/L4/memory, with symbols like `DTLB1_MISSES`, `TLB2_PTE_WRITES`, `L1D_ONCHIP_L3_SOURCED_WRITES`, and `L1I_OFFBOOK_L4_SOURCED_WRITES`.
- Dependencies and integration: This is the family-specific expansion layer above `basic.json`; downstream metrics must use these older z196 names rather than z17’s `DCW_*`/`ITLB2_*` vocabulary.
- Risks and study notes: The source-location naming model differs materially from z17, so metric portability across s390 generations is low. The event code space has gaps, which suggests hardware-defined numbering rather than dense logical ordering.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/basic.json`
- Purpose and symbols: Baseline zEC12 core PMU events, structurally matching z196 basic counters: total cycles/instructions, L1 I/D directory writes and penalty cycles, and problem-state counterparts.
- Dependencies and integration: This provides the minimum `CPU-M-CF` namespace for zEC12 perf support and is the likely dependency base for any transaction or cache metrics on this family.
- Risks and study notes: The near-identity with z196 suggests deliberate cross-generation compatibility for basic counters. Study differences in extended files rather than expecting novelty here.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/crypto.json`
- Purpose and symbols: zEC12 crypto event table for `PRNG`, `SHA`, `DEA`, and `AES`, using the same 64-79 code range and naming pattern as z196.
- Dependencies and integration: Perf can reuse the symbolic model for crypto accelerator accounting on zEC12, again limited to classic algorithms and contention counters.
- Risks and study notes: The file is easy to compare against z196 and can be treated as a compatibility baseline for pre-z17 crypto PMU support. Absence of ECC/PAI-style detail is itself an architectural constraint visible in the JSON.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/extended.json`
- Purpose and symbols: zEC12 extended events add TLB counters, cache-source attribution across L2/L3/L4 and intervention states, plus transactional execution counters `TX_NC_TEND`, `TX_C_TEND`, `TX_NC_TABORT`, `TX_C_TABORT_*`.
- Dependencies and integration: `transaction.json` depends directly on these `TX_*` symbols. The rest of the file enriches source-attribution analysis for L1 misses via detailed `L1D_*` and `L1I_*` source counters.
- Risks and study notes: This file introduces transaction support on zEC12 in a raw-event form, but only the dedicated metric file uses a small subset. The numerous `_IV` counters distinguish intervention paths, which is critical when reading cache-source totals because plain and `_IV` variants are separate events.

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_zec12/transaction.json`
- Purpose and symbols: Minimal metric file defining a single `transaction` metric as the sum of completed and aborted constrained/non-constrained transactional events.
- Dependencies and integration: It depends entirely on `TX_C_TEND`, `TX_NC_TEND`, `TX_NC_TABORT`, `TX_C_TABORT_SPECIAL`, and `TX_C_TABORT_NO_SPECIAL` from the same family’s `extended.json`.
- Risks and study notes: Unlike z17’s transaction metrics, there is no `has_event` guard, so this expression assumes the referenced events exist on any target using this file. The metric is a raw transaction-attempt volume, not a success rate.

## `sources/bpf-next/tools/perf/pmu-events/arch/test/arch-std-events.json`
- Purpose and symbols: Test-only standard-architecture event definition containing one shared symbol, `L3_CACHE_RD`, with `EventCode` `0x40`.
- Dependencies and integration: `arch/test/test_soc/cpu/cache.json` consumes this through `ArchStdEvent`, so this file acts as a reusable registry entry for indirection testing.
- Risks and study notes: The file is intentionally tiny; its main value is validating that standard event aliases resolve correctly rather than exercising complex PMU metadata.

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/branch.json`
- Purpose and symbols: Test SoC CPU branch event table with two local events, `bp_l1_btb_correct` and `bp_l2_btb_correct`.
- Dependencies and integration: It contributes branch-domain events to the synthetic `test_soc/cpu` dataset, likely for parser and discovery tests rather than real hardware profiling coverage.
- Risks and study notes: Naming is lowercase and SoC-specific, unlike many production PMU files; that is useful for validating case and naming flexibility in the loader.

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/cache.json`
- Purpose and symbols: Minimal test file declaring a single event by reference with `ArchStdEvent: "L3_CACHE_RD"` instead of restating code/description fields.
- Dependencies and integration: It directly depends on `arch/test/arch-std-events.json` and validates that perf can import a standard event into a CPU-local JSON file.
- Risks and study notes: Because the event body is indirect, failures here would point to alias-resolution logic rather than PMU encoding logic. This is a good file to study when tracing standardized event reuse.

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/metrics.json`
- Purpose and symbols: Synthetic metric corpus for parser/expression testing. It includes simple metrics (`CPI`, `IPC`), escaped event names (`l1d\\-loads\\-misses`), helper functions (`max`, `d_ratio`), grouped metrics (`MetricGroup: "group1"`), and recursive/self-referential metrics (`M1`, `M2`, `M3`).
- Dependencies and integration: It depends on perf’s metric-expression language rather than a single PMU file, and likely exercises expansion of metric-to-metric references (`cache_miss_cycles` uses other metrics).
- Risks and study notes: `M1`/`M2` are mutually recursive and `M3` is self-recursive, so they look intentionally invalid or stress-oriented; any consumer must detect cycles. `CPI` depends on `IPC` being resolvable first, showing that metric ordering cannot be treated as evaluation order.

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/other.json`
- Purpose and symbols: Test CPU event file covering richer x86-style fields beyond name/code, including `Counter`, `UMask`, and `SampleAfterValue`.
- Dependencies and integration: It exercises perf JSON parsing for optional encoding fields and mixed naming styles such as dotted `SEGMENT_REG_LOADS.ANY` and uppercase identifiers.
- Risks and study notes: This file is useful for schema study because it shows per-event counter constraints and sampling defaults. The heterogeneity suggests it is meant to validate parsing breadth rather than represent one coherent PMU block.

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/uncore.json`
- Purpose and symbols: Synthetic uncore PMU event set mixing several unit namespaces: `hisi_sccl,ddrc`, `CBO`, `hisi_sccl,l3c`, `imc_free_running`, and `imc`.
- Dependencies and integration: It tests perf handling of uncore units, vendor-prefixed names (`uncore_hisi_*`, `uncore_imc_*`), counter-control fields (`CounterMask`, `Invert`, `EdgeDetect`), and event names containing hyphens.
- Risks and study notes: The file intentionally mixes naming conventions and unit syntaxes, so consumers cannot assume a normalized unit format. `event-hyphen` and `event-two-hyph` are likely parser edge cases for event-name tokenization.

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/sys/uncore.json`
- Purpose and symbols: System-level uncore test definitions for `sys_ddr_pmu`, `sys_ccn_pmu`, and `sys_cmn_pmu`, using three different code-key fields: `EventCode`, `ConfigCode`, and `EventidCode` plus `NodeType`.
- Dependencies and integration: This file validates perf support for PMU-specific encoding schemas and `Compat` matching rules, including plain values and regex-like patterns such as `(434|436|43c|43a).*`.
- Risks and study notes: The variation in encoding keys is the main study point; loaders must dispatch on field names rather than assuming `EventCode`. `Compat` values appear semantically different across entries, so compatibility matching is PMU-specific, not globally uniform.
