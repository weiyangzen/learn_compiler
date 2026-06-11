## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/cache.json`
- Purpose: Zen 3 cache/IC/L2/L3 PMU catalog for core PMCs plus `L3PMC`; it defines request, hit/miss, prefetch, latency, instruction-cache, op-cache, and L3 lookup events.
- Important symbols/config: `l2_request_g1/g2`, `l2_cache_req_stat`, `l2_pf_*`, `ic_tag_hit_miss`, `op_cache_hit_miss`, `l3_*`, and `xi_*`; several entries use composite `UMask` values such as `0xf9`, `0xf6`, and `0xff`, and some switch unit to `L3PMC`.
- Dependencies/integration/risks: `amdzen3/recommended.json` builds most cache metrics from these names; latency counters document built-in divisors (`/4`, `/16`) and require companion fill/request counts, while “use X instead” descriptions show that some raw events are legacy or intentionally superseded.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/core.json`
- Purpose: Zen 3 execution-core retirement and branch/divider/IBS table; this is the main source for non-memory architectural progress counters.
- Important symbols/config: the `ex_ret_*` family dominates, especially `ex_ret_instr`, `ex_ret_brn*`, `ex_ret_cond`, `ex_div_*`, `ex_tagged_ibs_ops.*`, and `ex_ret_fused_instr`; `PublicDescription` fields carry extra semantic detail beyond the short descriptions.
- Dependencies/integration/risks: `recommended.json` uses these for branch misprediction and macro-op retirement views; `ex_ret_ops` is explicitly marked legacy in favor of `macro_ops_retired`, and branch counters split all/taken/indirect/far paths, so denominator choice matters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/data-fabric.json`
- Purpose: small Zen 3 Data Fabric uncore table on `DFPMC`, package-scoped with `PerPkg`.
- Important symbols/config: four `remote_outbound_data_controller_*` events model remote-link 32B traffic, and eight `dram_channel_data_controller_*` events model DRAM-channel 64B traffic.
- Dependencies/integration/risks: `recommended.json` sums these into node-level bandwidth metrics; the file is repetitive and visibly copy-pasted, with controller `1..7` descriptions still saying “Controller 0,” which is harmless to encoding but risky for readers.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/floating-point.json`
- Purpose: Zen 3 floating-point/SIMD PMU table covering pipeline occupancy, retired FLOPs, move elimination, serializing ops, and FP dispatch faults.
- Important symbols/config: `fpu_pipe_assignment.*`, `fp_ret_sse_avx_ops.*`, `fp_num_mov_elim_scal_op.*`, `fp_retired_ser_ops.*`, and `fp_disp_faults.*`; descriptions distinguish speculative dispatch counters from retire-based counters.
- Dependencies/integration/risks: `recommended.json` reuses `fp_disp_faults` as `sse_avx_stalls`; `fp_ret_sse_avx_ops.*` can exceed 15 counts/cycle and explicitly require MergeEvent handling, so naive raw counting can understate activity.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/memory.json`
- Purpose: Zen 3 load/store, cache-fill source, TLB, prefetch, MAB, misalignment, and lock-related event catalog.
- Important symbols/config: `ls_dispatch.*`, `ls_dmnd_fills_from_sys.*`, `ls_any_fills_from_sys.*`, `ls_l1_d_tlb_miss.*`, `ls_tablewalker.*`, `ls_pref_instr_disp.*`, `ls_sw_pf_dc_fills.*`, `ls_hw_pf_dc_fills.*`, and `ls_alloc_mab_count`.
- Dependencies/integration/risks: `recommended.json` derives L1 fill, TLB, and access metrics from here; the file mixes speculative and non-speculative events, and several counters use vendor-defined composite masks or MergeEvent-sensitive semantics, especially `ls_alloc_mab_count`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/other.json`
- Purpose: Zen 3 front-end/dispatch stall table for op-queue empty state and token/resource bottlenecks.
- Important symbols/config: `de_dis_uop_queue_empty_di0`, `de_dis_cops_from_decoder.disp_op_type.*`, and the `de_dis_dispatch_token_stalls1/2.*` families.
- Dependencies/integration/risks: `recommended.json` uses decoder dispatch counters for `macro_ops_dispatched`; the table is intentionally low-level, so study value comes from pairing it with retirement counters to separate front-end starvation from back-end token pressure.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/recommended.json`
- Purpose: curated Zen 3 alias/metric layer intended for user-facing perf metrics rather than raw vendor event names.
- Important symbols/config: derived metrics include `branch_misprediction_ratio`, `all_l2_cache_*`, `l3_read_miss_latency`, `op_cache_fetch_miss_ratio`, `ic_fetch_miss_ratio`, `macro_ops_dispatched`, and DFPMC bandwidth aggregates with explicit `ScaleUnit` and one `MetricConstraint`.
- Dependencies/integration/risks: expressions reference symbols from `core.json`, `cache.json`, `memory.json`, `other.json`, and `data-fabric.json`; the main study point is unit discipline, because formulas embed divisors, MiB beat scales, and assumptions like `NO_GROUP_EVENTS`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/branch.json`
- Purpose: Zen 4 branch prediction and retired-branch table.
- Important symbols/config: speculative front-end signals `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, plus retired execution counters `ex_ret_brn*`, `ex_ret_ind_brch_instr`, `ex_ret_cond`, and new unconditional branch events `0x1c8/0x1c9`.
- Dependencies/integration/risks: `recommended.json` consumes `ex_ret_brn` and `ex_ret_brn_misp`; this file mixes speculative predictor activity with non-speculative retirement counts, so ratios must be built carefully.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/cache.json`
- Purpose: Zen 4 cache/locality catalog spanning MAB allocation, data-source attribution, L2/L3 request status, prefetcher subtypes, and IC/op-cache access behavior.
- Important symbols/config: `ls_*fills_from_sys.*`, `l2_request_g1.*`, `l2_cache_req_stat.*`, typed `l2_pf_hit_l2.*` and `l2_pf_miss_*.*`, `ic_tag_hit_miss.*`, `op_cache_hit_miss.*`, `l3_lookup_state.*`, and sampled-latency pairs on `L3PMC` with `EnAllCores`, `EnAllSlices`, `SliceId`, and `ThreadMask`.
- Dependencies/integration/risks: `recommended.json` derives most cache metrics from this file; there is a visible typo in `BriefDescript6ion` for `ls_inef_sw_pref.all`, and many “all” counters are composite aliases whose meaning comes entirely from the vendor mask definition.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/core.json`
- Purpose: Zen 4 core baseline for retired instructions/ops, divider activity, no-retire reasons, microcode retirement, and a few architectural load/store events.
- Important symbols/config: `ex_ret_instr`, `ex_ret_ops`, `ex_no_retire.*`, `ls_not_halted_cyc`, `ls_not_halted_p0_cyc.p0_freq_cyc`, `ex_ret_ucode_instr/ops`, `ex_tagged_ibs_ops.*`, and `ex_ret_fused_instr`.
- Dependencies/integration/risks: `pipeline.json` depends on this file for dispatch-slot denominators and no-retire breakdowns; `ex_no_retire.load_not_complete` uses `UMask 0xa2`, which is clearly a vendor composite rather than a simple one-bit selector.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/data-fabric.json`
- Purpose: large Zen 4 Data Fabric uncore table for DRAM/coherent-station traffic, DMA via IOMs, CPU-moderator interface traffic, and inter-socket xGMI traffic.
- Important symbols/config: repeated indexed families such as `local/remote_processor_*_cs*`, `*_iom*`, `*_ccm*`, and `*_link*`; all entries are `PerPkg` and `Unit: DFPMC`, so they are package-level inputs to bandwidth metrics.
- Dependencies/integration/risks: `recommended.json` turns these long enumerations into readable aggregate throughput metrics; the main maintenance risk is copy/paste drift across dozens of nearly identical lines, especially because descriptions encode beat size differences.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/floating-point.json`
- Purpose: expanded Zen 4 FP/SIMD retirement taxonomy, much richer than Zen 3, covering x87, scalar/vector FP, SIMD integer, width buckets, packed op types, and dispatch faults.
- Important symbols/config: `fp_ret_x87_fp_ops.*`, `fp_ret_sse_avx_ops.*` including `bfloat_mac_flops`, `fp_ops_retired_by_width.*`, `fp_ops_retired_by_type.*`, `sse_avx_ops_retired.*`, `fp_pack_ops_retired.*`, `packed_int_op_type.*`, and `fp_disp_faults.*`.
- Dependencies/integration/risks: `recommended.json` only directly uses `fp_disp_faults.sse_avx_all`, but this file exposes far deeper workload-characterization data; many subtype `UMask` values are category codes rather than plain bit flags, so “all” versus subtype semantics must be read literally from the table.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/memory-controller.json`
- Purpose: Zen 4 UMC PMU table for memory clock cycles, ACTIVATE/PRECHARGE/CAS commands, and data bus busy clocks.
- Important symbols/config: `umc_mem_clk`, `umc_act_cmd.*`, `umc_pchg_cmd.*`, `umc_cas_cmd.*`, and `umc_data_slot_clks.*`; `RdWrMask` selects read/write/all variants and `Unit: UMCPMC` marks these as memory-controller counters.
- Dependencies/integration/risks: `recommended.json` uses these for bus utilization, CAS ratios, and bandwidth estimates; the study note is that these formulas assume controller-level timing and 64-byte transfer granularity, not core-retirement semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/memory.json`
- Purpose: Zen 4 memory-side core PMU table for LS dispatch, store/load forwarding conflicts, DTLB/ITLB behavior, misaligned loads, and TLB flushes.
- Important symbols/config: `ls_dispatch.*`, `ls_stlf`, `ls_l1_d_tlb_miss.*`, `ls_misal_loads.*`, `ls_tlb_flush.all`, `bp_l1_tlb_miss_l2_tlb_*`, and `bp_l1_tlb_fetch_hit.*`.
- Dependencies/integration/risks: `recommended.json` builds TLB metrics from these names while `cache.json` supplies fill-source attribution; page-size-specific counters and `all` counters coexist, so double counting is an easy study mistake.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/other.json`
- Purpose: Zen 4 front-end and dispatch-stall table for op source, queue emptiness, token stalls, and unused dispatch-slot accounting.
- Important symbols/config: `resyncs_or_nc_redirects`, `de_op_queue_empty`, `de_src_op_disp.*`, `de_dis_ops_from_decoder*`, `de_dis_dispatch_token_stalls1/2.*`, and `de_no_dispatch_per_slot.*`.
- Dependencies/integration/risks: `pipeline.json` is built directly on these counters plus `core.json` and `branch.json`; there is visible naming inconsistency between `de_dis_ops_from_decoder.any_fp_dispatch` and `de_dis_ops_from_decoder.disp_op_type.any_integer_dispatch`, so consumers should not over-assume strict naming regularity.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/pipeline.json`
- Purpose: Zen 4 derived top-down style pipeline metric layer.
- Important symbols/config: `total_dispatch_slots = 6 * ls_not_halted_cyc` is the central denominator; level-1 metrics split work into `frontend_bound`, `bad_speculation`, `backend_bound`, `smt_contention`, and `retiring`, and level-2 metrics refine those using `ex_no_retire.*`, `resyncs_or_nc_redirects`, `ex_ret_ucode_ops`, and raw `cpu@...cmask=0x6@` syntax.
- Dependencies/integration/risks: this file composes events from `core.json`, `other.json`, and `branch.json`; the key risk is parser/evaluation support, because formulas depend on chained metric reuse, perf event modifiers, and sane divide-by-zero handling.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/recommended.json`
- Purpose: curated Zen 4 metric pack combining cache/TLB/core/data-fabric/UMC counters into user-facing ratios, locality summaries, and bandwidth estimates.
- Important symbols/config: it mirrors Zen 3 cache/TLB metrics but expands heavily into DFPMC and UMCPMC aggregates such as `dram_*`, `*_dma_*`, `*_ccm*`, `local_socket_outbound_data_from_all_links`, and `umc_*` rates/bandwidths.
- Dependencies/integration/risks: this is the cross-file binding layer for `branch.json`, `cache.json`, `core.json`, `data-fabric.json`, `memory-controller.json`, `memory.json`, and `other.json`; there are visible duplicate metric definitions for `umc_cas_cmd_read_ratio` and `umc_cas_cmd_rate`, which is a concrete maintenance/schema risk.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/branch-prediction.json`
- Purpose: focused Zen 5 branch-prediction/TLB-fetch table rather than a full core PMU set.
- Important symbols/config: ITLB miss/hit families `bp_l1_tlb_miss_l2_tlb_*` and `bp_l1_tlb_fetch_hit.*`, predictor activity `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, and redirect outcomes `bp_redirects.*`.
- Dependencies/integration/risks: the vocabulary closely follows Zen 4, so later Zen 5 metrics can likely reuse familiar naming patterns; `bp_redirects.all` omits an explicit `UMask`, which is a visible ambiguity for strict consumers and worth checking against the PMU schema/parser behavior.
