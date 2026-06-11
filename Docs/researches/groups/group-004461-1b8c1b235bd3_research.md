## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/data-fabric.json`
Purpose: large Zen 5 Data Fabric PMU event catalog for socket/DRAM, IO root complex, core-fabric interface, and cross-socket link traffic. It is the raw counter namespace that higher-level bandwidth metrics consume.

Important symbols/configuration: every entry is an `EventName` plus `EventCode`, `UMask`, `PerPkg: "1"`, and `Unit: "DFPMC"`. Naming is systematic by direction/scope/channel, e.g. `local_or_remote_socket_read_data_beats_dram_[0-11]`, `*_io_[0-7]`, `*_cfi_[0-15]`, `*_link_[0-5]`. Counter semantics vary by interface: DRAM and IO beats are described as 64-byte beats; CFI inbound is 32-byte beats while CFI outbound is 64-byte beats.

Dependencies/integration: `recommended.json` aggregates many of these per-channel counters into package-level bandwidth metrics by summing all indexed events and dividing by `duration_time`. The consistent suffix numbering is what makes those formulas practical.

Risks: this file is extremely repetition-heavy, so off-by-one channel omissions, wrong `UMask`, or mismatched beat-width assumptions are easy to introduce and hard to eyeball. Metric scale units downstream depend on the byte width in descriptions; mixing 32-byte and 64-byte beat families incorrectly would skew reported MB/s.

Study notes: the key structure is not individual entries but the taxonomy: local vs remote vs combined, read vs write, DRAM vs IO vs CFI vs link, and interface fanout counts. Verify any future metric against the correct family and beat width.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/decode.json`
Purpose: Zen 5 front-end/decode/dispatch event table, centered on op source selection and dispatch stall attribution.

Important symbols/configuration: `de_src_op_disp.*` splits dispatched ops by x86 decoder vs op cache; `de_dis_ops_from_decoder.*` splits decoder output toward FP vs integer units; `de_dispatch_stall_cycle_dynamic_tokens_part1/part2.*` attribute dispatch stalls to PRF, load/store queue, taken-branch buffer, FP scheduler, ALU/AGEN tokens, execution flush recovery, and retire queue pressure; `de_no_dispatch_per_slot.*` counts unused dispatch slots rather than cycles.

Dependencies/integration: `pipeline.json` depends heavily on `de_no_dispatch_per_slot.*` and `de_src_op_disp.all` for top-down style metrics. Event naming is part of the public metric ABI.

Risks: some events count cycles while others count slots; confusing them would distort ratios. Part1/part2 split means consumers must know which stall families are mutually exclusive vs additive. Naming is verbose but precise; renames would break metric expressions.

Study notes: the highest-value events here are `de_src_op_disp.all` and `de_no_dispatch_per_slot.*`, because they anchor the derived pipeline metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/execution.json`
Purpose: Zen 5 execution/retirement event catalog covering retired instructions/ops, branch behavior, divider usage, retirement stalls, microcode, IBS tagging, and fused instructions.

Important symbols/configuration: base retire counters are `ex_ret_instr`, `ex_ret_ops`, branch families `ex_ret_brn*`, divider `ex_div_*`, and no-retire attribution `ex_no_retire.*`. `ex_ret_ucode_instr`/`ex_ret_ucode_ops` distinguish microcoded work. `ex_tagged_ibs_ops.*` exposes IBS tagging state.

Dependencies/integration: `pipeline.json` uses `ex_ret_ops`, `ex_ret_ucode_ops`, and `ex_no_retire.*`; `recommended.json` uses branch metrics via `ex_ret_brn` and `ex_ret_brn_misp`. These names form core cross-file dependencies.

Risks: `ex_no_retire.load_not_complete` has `UMask: "0xa2"`, unlike the simpler bitmasks nearby, so consumers should treat it as vendor-defined composition rather than a plain single-cause flag. Several branch counters overlap semantically; choosing the wrong numerator/denominator can subtly alter interpretation.

Study notes: for throughput analysis, start with `ex_ret_ops`; for branch quality, use `ex_ret_brn*`; for stall attribution, pair `ex_no_retire.not_complete` with `ex_no_retire.load_not_complete`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/floating-point.json`
Purpose: Zen 5 FP/SIMD/MMX packed-op event catalog, exposing counts by ISA family, width, and operation class.

Important symbols/configuration: the file is organized into layered views: legacy x87 (`fp_ret_x87_fp_ops.*`), SSE/AVX FLOPs (`fp_ret_sse_avx_ops.*`), width (`fp_ops_retired_by_width.*`), scalar/vector type (`fp_ops_retired_by_type.*`), integer SIMD type (`sse_avx_ops_retired.*`), packed FP width/type (`fp_pack_ops_retired.*`), packed integer width/type (`packed_int_op_type.*`), and FP dispatch faults (`fp_disp_faults.*`).

Dependencies/integration: `recommended.json` references `fp_disp_faults.sse_avx_all` as `sse_avx_stalls`. The rest are standalone performance event names available to perf tooling.

Risks: many `UMask` values are encoded as grouped class selectors rather than orthogonal bits, so “all” counters are not always the OR of independent primitives in an intuitive way. Terminology mixes “ops” and “flops”; users need to track whether counts represent uops, instructions, or weighted FLOPs.

Study notes: this is best read as multiple orthogonal taxonomies over the same execution domain. Pick one taxonomy per analysis axis: width, type, ISA family, or fault class.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/inst-cache.json`
Purpose: Zen 5 instruction-cache and op-cache event definitions, plus fetch IBS tagging.

Important symbols/configuration: `ic_cache_fill_l2` and `ic_cache_fill_sys` distinguish L1I fill source broadly; `ic_fetch_ibs_events.*` exposes IBS fetch lifecycle; `ic_tag_hit_miss.*` counts instruction-cache access/hit/miss classes; `op_cache_hit_miss.*` does the same for the op cache.

Dependencies/integration: `recommended.json` uses `op_cache_hit_miss.op_cache_miss`, `op_cache_hit_miss.all_op_cache_accesses`, `ic_tag_hit_miss.instruction_cache_miss`, and `ic_tag_hit_miss.all_instruction_cache_accesses` for fetch miss ratios.

Risks: the instruction-cache miss ratio description explicitly notes misses hidden by op-cache hits, so the metric is front-end-path specific, not a universal fetch miss ratio. IBS tagged vs valid samples are also easy to confuse.

Study notes: the file provides both coarse fill-source counters and direct hit/miss ratios; the latter are the ones tied into recommended metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/l2-cache.json`
Purpose: Zen 5 L2 request, hit/miss, prefetch, and fill-source event catalog.

Important symbols/configuration: request generation is split across `l2_request_g1.*` and `l2_request_g2.*`; status/result lives under `l2_cache_req_stat.*`; prefetch outcomes are broken into `l2_pf_hit_l2.*`, `l2_pf_miss_l2_hit_l3.*`, and `l2_pf_miss_l2_l3.*`; source attribution is `l2_fill_rsp_src.*`. Names distinguish IC vs DC paths, demand vs prefetch, and local vs far memory/cache sources.

Dependencies/integration: `recommended.json` builds most L2 access/hit/miss PTI metrics directly from this file. Expressions combine base requests with prefetch result counters, so naming stability matters.

Risks: there is overlap between request-side and result-side families; summing across both can double-count if the distinction is missed. `all_dc`, `all_no_prefetch`, and `all` have different inclusion rules. Source counters include alternate memory, which changes locality assumptions.

Study notes: the most useful conceptual split is request origin (`l2_request_g1`) vs access outcome (`l2_cache_req_stat`) vs prefetch outcome vs fill source.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/l3-cache.json`
Purpose: Zen 5 L3 PMU definitions for lookup hit/miss and sampled miss-latency by source locality.

Important symbols/configuration: all entries use `Unit: "L3PMC"`. `l3_lookup_state.*` provides direct L3 access/hit/miss counts. `l3_xi_sampled_latency.*` and `l3_xi_sampled_latency_requests.*` pair summed sampled latency with sampled request counts for DRAM near/far, near/far cache, and extension memory near/far. Latency events also carry `EnAllCores`, `EnAllSlices`, `SliceId`, and `ThreadMask`.

Dependencies/integration: `recommended.json` divides `l3_xi_sampled_latency.*` by `l3_xi_sampled_latency_requests.*` to compute average read-miss latency, and uses `l3_lookup_state.*` for access/miss totals.

Risks: latency counters are sampled aggregates, not raw cycle sums for all misses. The extra slice/core/thread config fields are part of the ABI for correct programming; omitting them would change semantics.

Study notes: always pair `*_latency` with the matching `*_requests`; neither is meaningful alone for averages.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/load-store.json`
Purpose: Zen 5 load/store subsystem event catalog spanning dispatch, fill source locality, DTLB misses, prefetch activity, misalignment, MAB pressure, and TLB flushes.

Important symbols/configuration: central families are `ls_dispatch.*`, `ls_dmnd_fills_from_sys.*`, `ls_any_fills_from_sys.*`, `ls_l1_d_tlb_miss.*`, `ls_sw_pf_dc_fills.*`, and `ls_hw_pf_dc_fills.*`. The file also exposes `ls_not_halted_cyc` and `ls_not_halted_p0_cyc.p0_freq_cyc`, which serve as time/reference denominators. `ls_alloc_mab_count` is an occupancy-style counter.

Dependencies/integration: `pipeline.json` uses `ls_not_halted_cyc`; `recommended.json` uses many locality fill counters plus DTLB/TLB flush counters. This file is one of the main metric backbones.

Risks: visible typo `BriefDescript6ion` on `ls_inef_sw_pref.all` may break tooling that expects `BriefDescription`. Locality categories are subtle: `near_cache`, `far_cache`, `dram_io_near`, `dram_io_far`, and `alternate_memories` are distinct and reused across demand/prefetch families.

Study notes: demand fills, any fills, software-prefetch fills, and hardware-prefetch fills share the same locality vocabulary; learn that vocabulary once and reuse it.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/memory-controller.json`
Purpose: Zen 5 integrated memory controller PMU definitions for command counts and data-bus occupancy.

Important symbols/configuration: all events are `PerPkg: "1"` and `Unit: "UMCPMC"`. Command families are `umc_act_cmd.*`, `umc_pchg_cmd.*`, and `umc_cas_cmd.*`, each split into `.all`, `.rd`, and `.wr` variants via `RdWrMask`. `umc_mem_clk` is the time base; `umc_data_slot_clks.*` reports data-bus utilization.

Dependencies/integration: `recommended.json` derives utilization, command rates, read/write ratios, and estimated bandwidth from these counters.

Risks: bandwidth metrics downstream assume 64 bytes per CAS command. That assumption is encoded in formulas, not here, so changes must stay synchronized across files. `PerPkg` means aggregation semantics differ from per-core PMUs.

Study notes: this file is small but important because it supplies both numerator and denominator counters for controller-level metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/pipeline.json`
Purpose: derived Zen 5 pipeline metrics, effectively a top-down analysis layer over lower-level PMU events.

Important symbols/configuration: `total_dispatch_slots` is the base derived metric `8 * ls_not_halted_cyc`. Level-1 buckets are `frontend_bound`, `bad_speculation`, `backend_bound`, `smt_contention`, and `retiring`. Level-2 splits refine frontend latency vs bandwidth, bad speculation from mispredicts vs resyncs, backend by memory vs CPU, and retiring by fastpath vs microcode. Expressions use `d_ratio(...)`, metric composition, and a raw perf event selector with `cmask=0x8`.

Dependencies/integration: depends on decode, execution, load-store, and branch-prediction events. Notably it references `bp_redirects.resync`, which is outside the visible subset and therefore an external dependency for this file.

Risks: formulas mix slot-based and op-based quantities intentionally; editing them requires preserving units. The raw selector string inside `frontend_bound_by_latency` is fragile. Missing referenced events from the architecture set would break metric resolution.

Study notes: treat this as the semantic layer above raw PMU JSONs. Understanding the exact denominator choice is critical before reusing or modifying any metric.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/recommended.json`
Purpose: curated Zen 5 metrics spanning branch prediction, cache/TLB behavior, FP stalls, memory controller health, and data-fabric bandwidth.

Important symbols/configuration: metric names are user-facing and grouped with `MetricGroup`. Expressions mix raw events, derived metrics (`instructions`, `duration_time`), and cross-file events. The data-fabric section explicitly sums per-channel/link counters and applies pre-chosen `ScaleUnit` values such as `6.4e-5MB/s` or `3.2e-5MB/s` based on beat width.

Dependencies/integration: this file is the integration hub. It pulls from decode, execution, inst-cache, load-store, l2-cache, l3-cache, memory-controller, data-fabric, and external branch-prediction definitions (`bp_l1_tlb_miss_*`). It also uses the standard `instructions` alias.

Risks: the file encodes hardware knowledge in formulas, especially byte-per-beat scaling and which channels belong to each family. Any missing per-channel term silently underreports bandwidth. Several metrics depend on event names not present in this subset, so local validation requires the rest of the architecture tree.

Study notes: use this as the quickest map of which raw events matter operationally. It also reveals the intended stable public metric surface for Zen 5.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/branch-prediction.json`
Purpose: Zen 6 branch-prediction and instruction-TLB event definitions, including frontend redirect causes.

Important symbols/configuration: ITLB path is `bp_l1_tlb_miss_l2_tlb_hit`, `bp_l1_tlb_miss_l2_tlb_miss.*`, and `bp_l1_tlb_fetch_hit.*`. Prediction/redirect behavior includes `bp_pipe_correct`, `bp_var_target_pred`, `bp_early_redir`, and `bp_fe_redir.*`.

Dependencies/integration: `amdzen6/pipeline.json` depends on `bp_fe_redir.resync` for bad-speculation splitting. The ITLB events are also natural dependencies for recommended/cache/TLB metrics, though no zen6 recommended file is present in this subset.

Risks: `bp_fe_redir.all` omits `UMask`, unlike its subevents, so it relies on implicit all-subevent encoding. Redirect, correction, and early-redirection events are easy to misuse because they are related but not interchangeable.

Study notes: the rename from Zen 5-style `bp_redirects` to Zen 6 `bp_fe_redir` matters for metric portability.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/decode.json`
Purpose: Zen 6 front-end/decode/dispatch event catalog.

Important symbols/configuration: structurally similar to Zen 5, but some names changed: `de_dis_ops_from_decoder.any_fp` / `any_int`, and `de_dispatch_stall_cycle_dynamic_tokens_part2.*` now expose individual integer scheduler token stalls (`int_sq0`..`int_sq5`) plus `ret_q` and `.all` instead of Zen 5’s ALU/AGEN/flush/RETQ mix.

Dependencies/integration: `amdzen6/pipeline.json` still depends on `de_no_dispatch_per_slot.*` and `de_src_op_disp.all`. The deeper stall counters support more detailed backend resource diagnosis.

Risks: there is visible naming inconsistency: the first part2 event is `de_disp_stall_cycles_dynamic_tokens_part1.int_phy_reg_file_rsrc_stall`, but the rest use `de_dispatch_stall_cycle...`; consumers relying on exact prefixes need care. Cross-generation tooling cannot assume Zen 5 and Zen 6 subevent names match.

Study notes: compare this file side-by-side with Zen 5 to see what AMD reclassified as dispatch bottlenecks in Zen 6.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/execution.json`
Purpose: Zen 6 execution/retirement PMU catalog, with branch, divider, no-retire, microcode, IBS, and memory-profiler IBS support.

Important symbols/configuration: core counters remain `ex_ret_instr`, `ex_ret_ops`, `ex_ret_brn*`, `ex_div_*`, `ex_no_retire.*`, `ex_ret_ucode_*`, and `ex_ret_fused_instr`. Zen 6 adds a second IBS family `ex_mprof_ibs_ops.*` for memory profiling, and expands the tagged/filtered/valid lifecycle under `ex_tagged_ibs_ops.*`.

Dependencies/integration: `amdzen6/pipeline.json` uses `ex_ret_ops`, `ex_ret_ucode_ops`, and `ex_no_retire.*`. Branch counters pair with `bp_fe_redir.resync` in derived metrics.

Risks: `ex_no_retire.all` present in Zen 5 is absent here, so metrics must use the available subevents directly. Multiple near-duplicate branch names (`ex_ret_brn_ind`, `ex_ret_brn_uncond`, `ex_ret_brn_cond`) raise portability risks for copied formulas.

Study notes: the main Zen 6-specific addition in this subset is richer IBS observability, especially the separate memory-profiler tagged-op counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/floating-point.json`
Purpose: Zen 6 FP/SIMD/MMX event catalog, broader than Zen 5 and extended to 512-bit packed operations.

Important symbols/configuration: it keeps the layered structure of Zen 5 but renames families (`fp_ops_ret_by_width`, `fp_ops_ret_by_type`, `fp_sse_avx_ops_ret`, `fp_pack_ops_ret`, `fp_pack_int_ops_ret`) and adds `fp_pack_512b_ops_ret.*` and `fp_nsq_read_stalls.*`. Operation classes now include moves, bfloat, VNNI, and 512-bit categories.

Dependencies/integration: standalone event namespace; likely intended for higher-level metrics, but only `fp_disp_faults.*` obviously mirrors the Zen 5 recommended metric usage pattern within the visible subset.

Risks: there are suspicious visible issues. `fp_ret_sse_avx_ops.packed_double_flops`, `scalar_half_flops`, and `packed_half_flops` all use `UMask: "0xa0"`, which suggests aliasing or a data error. `fp_nsq_read_stalls.fp_prf`, `.k_prf`, `.fp_sq`, and `.all` all share `UMask: "0x0e"`, so the subevent split may be wrong or intentionally collapsed. These deserve verification before relying on them.

Study notes: this file shows the largest cross-generation surface growth. The 512-bit and VNNI additions are the clearest Zen 6 expansion points.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/inst-cache.json`
Purpose: Zen 6 instruction-cache/op-cache/fetch-IBS definitions, with more explicit instruction-fill source locality than Zen 5.

Important symbols/configuration: IBS lifecycle is simplified to `tagged`, `filtered`, and `valid`. Op cache names compress to `op_cache_hit_miss.hit/miss/all`. New `ic_fills_from_sys.*` adds locality/source attribution paralleling data-cache fill vocab: `local_l2`, `local_ccx`, `near_cache`, `dram_io_near`, `far_cache`, `dram_io_far`, `alt_mem`, etc.

Dependencies/integration: provides the raw counters needed for I-cache locality metrics and retains op-cache hit/miss counters usable in fetch-ratio metrics.

Risks: the Zen 5 direct `ic_tag_hit_miss.*` family is absent, so any metric copied from Zen 5 must be rewritten. Source-locality categories imply broader semantic scope than simple L1I hit/miss.

Study notes: this file reveals a shift from pure hit/miss accounting toward source-aware instruction-fill analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/l2-cache.json`
Purpose: Zen 6 L2 request/result/prefetch/fill-source event catalog, extended with system-bandwidth utilization counters.

Important symbols/configuration: base request/result/prefetch structure is close to Zen 5, but names are shortened in places (`dc_all`, `no_pf_all`, `alt_mem`). New `l2_sys_bw.*` counters expose system bandwidth utilization classes such as local/remote DRAM fill, SCM/CXL fill, NT writes, victims, and total utilization.

Dependencies/integration: these events support the same class of L2 metrics as Zen 5 and add a new system-bandwidth layer. No zen6 recommended file is present here, so the integration formulas are external to this subset.

Risks: `l2_request_g2.all` uses `UMask: "0x40"` even though the group includes a visible `0x20` subevent; that looks inconsistent and may be intentional or erroneous. Source-locality names changed slightly from Zen 5, which affects formula portability.

Study notes: the novel element is `l2_sys_bw.*`; it suggests Zen 6 perf support is moving beyond hit/miss counting into bandwidth characterization.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/l3-cache.json`
Purpose: Zen 6 L3 PMU definitions for lookup state and sampled latency by source, structurally very close to Zen 5.

Important symbols/configuration: `l3_lookup_state.*` and the paired `l3_xi_sampled_latency.*` / `l3_xi_sampled_latency_requests.*` families remain, still on `Unit: "L3PMC"` with `EnAllCores`, `EnAllSlices`, `SliceId`, and `ThreadMask`.

Dependencies/integration: intended to feed L3 access/miss/latency metrics exactly as in Zen 5, though the derived metric file is not included in this subset.

Risks: request counters are described as “Average sampled L3 requests”, which is wording that could confuse users expecting raw sampled counts; they are still the denominator counterpart for average-latency calculation. As with Zen 5, these are sampled source-specific latency aggregates, not universal load latency.

Study notes: semantically this is the least changed file across generations; portability is high here.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/load-store.json`
Purpose: Zen 6 load/store PMU catalog, preserving Zen 5’s locality-heavy fill accounting while renaming several event families.

Important symbols/configuration: key families remain `ls_dispatch.*`, `ls_dmnd_fills_from_sys.*`, `ls_any_fills_from_sys.*`, `ls_l1_d_tlb_miss.*`, `ls_sw_pf_dc_fills.*`, `ls_hw_pf_dc_fills.*`, `ls_not_halted_cyc`, and `ls_not_halted_p0_cyc.p0_freq_cyc`. Renames include `pure_ld/pure_st/ld_st`, `ls_st_commit_cancel.older_st_vis_dep`, `ls_mab_alloc.ls/hwpf/all`, and `alt_mem` instead of `alternate_memories`.

Dependencies/integration: `amdzen6/pipeline.json` uses `ls_not_halted_cyc`; the rest form the expected basis for cache/TLB locality metrics.

Risks: visible typo persists as `BriefDescript6ion` on `ls_inef_sw_pref.all`. Cross-generation formulas must account for renamed subevents like `l2_miss_all` vs Zen 5 `all_l2_miss`.

Study notes: conceptually it is the same locality model as Zen 5. Most migration work is name translation, not semantic relearning.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/memory-controller.json`
Purpose: Zen 6 UMC PMU definitions for command traffic and bus occupancy.

Important symbols/configuration: same small schema as Zen 5: `umc_mem_clk`, `umc_act_cmd.*`, `umc_pchg_cmd.*`, `umc_cas_cmd.*`, and `umc_data_slot_clks.*`, all with `PerPkg: "1"` and `Unit: "UMCPMC"`.

Dependencies/integration: provides the same raw controller counters a recommended metric file would use for utilization, CAS ratios, and bandwidth estimation.

Risks: because this file mirrors Zen 5 almost exactly, copy-forward formula errors are more likely than schema errors; the danger is assuming derived metric files were updated consistently elsewhere.

Study notes: treat it as a stable hardware-counter ABI across the two generations in this subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/pipeline.json`
Purpose: Zen 6 derived pipeline metrics, again implementing a top-down-style view over dispatch/retire behavior.

Important symbols/configuration: metric set is structurally identical to Zen 5: `total_dispatch_slots`, Level-1 buckets, and Level-2 splits for frontend, bad speculation, backend, and retiring. Expressions still use `d_ratio(...)` and raw `cpu@...cmask=0x8@` selectors.

Dependencies/integration: depends on zen6 decode, execution, load-store, and branch-prediction names. The key generation-specific dependency shift is `bp_fe_redir.resync` instead of Zen 5’s external `bp_redirects.resync`.

Risks: semantics rely on the exact same unit discipline as Zen 5, so slot-vs-op mistakes remain the main hazard. Because this file reuses formulas almost verbatim, stale copied event names are a maintenance risk, though the visible expressions do appear updated for the resync event.

Study notes: this is the quickest cross-generation comparison point for seeing which low-level name changes were abstracted away successfully and which were not.
