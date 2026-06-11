## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_hangcheck.c`
- Purpose: large live-selftest suite for GT hang detection, engine reset, reset accounting, queue replay, eviction during hangs, and atomic-context reset paths.
- Important symbols/configuration: `struct hang` packages a kernel context plus HWS/batch objects; `hang_init()`, `hang_create_request()`, `wait_until_running()`, and `hang_fini()` build a deliberately self-looping batch that writes its seqno then spins. `TEST_ACTIVE/TEST_OTHERS/TEST_SELF/TEST_PRIORITY` drive reset-matrix scenarios. `fake_hangcheck()` forces reset paths through `intel_gt_reset()`.
- Dependencies: heavily tied to i915 request/VMA/context internals, scheduler selftest helpers, heartbeat control, reset counters, GT wedge handling, `igt_spinner`, `igt_flush_test`, kthreads/workers, and atomic-section helpers.
- Integration role: this is the main validation layer for hangcheck/reset behavior across per-engine reset, full GT reset, GuC vs non-GuC behavior, request error propagation, pending queue survival, eviction waiters, and error-handler entrypoints. `intel_hangcheck_live_selftests()` registers the subtests behind `intel_has_gpu_reset()`.
- Risks: many tests intentionally manipulate reset flags, disable heartbeat, park requests in hung states, or inject reset timeouts; failures can wedge the GT, expose scheduler accounting bugs, or reveal subtle differences between GuC and KMD reset paths. Several paths depend on exact fence/error semantics (`-EIO`, seqno writes, callback waiters).
- Study notes: start with `hang_create_request()` because it shows the exact MI command stream used to fabricate hangs across GPU generations; then trace `__igt_reset_engine()`, `__igt_reset_engines()`, and `__igt_reset_evict_vma()` for the core reset scenarios.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_llc.c`
- Purpose: validates LLC-related GPU-to-CPU/ring frequency table programming on Gen6+ style platforms.
- Important symbols/configuration: `gen6_verify_ring_freq()` reads platform IA/ring constants with `get_ia_constants()`, computes expected values via `calc_ia_freq()`, then checks `GEN6_PCODE_READ_MIN_FREQ_TABLE` entries for every GPU frequency between `min_gpu_freq` and `max_gpu_freq`.
- Dependencies: runtime PM, RPS frequency conversion (`intel_gpu_freq()`), pcode reads (`snb_pcode_read()`), and LLC helpers implied by `struct intel_llc`.
- Integration role: `st_llc_verify()` is a thin wrapper used by other selftest entrypoints to confirm firmware tables agree with driver-side frequency math.
- Risks: failures indicate mismatched platform constants, incorrect pcode table interpretation, or frequency-scaler handling differences on Gen9+ (`GEN9_FREQ_SCALER`).
- Study notes: useful as a narrow consistency check between GT/RPS frequency units and CPU/ring coupling tables.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_llc.h`
- Purpose: minimal declaration header for the LLC selftest hook.
- Important symbols/configuration: forward-declares `struct intel_llc` and exports `int st_llc_verify(struct intel_llc *llc);`.
- Dependencies: none beyond the opaque `intel_llc` type.
- Integration role: lets other GT selftest code call the LLC verification without pulling in the implementation file.
- Risks: negligible; this is interface-only.
- Study notes: confirms the LLC selftest surface is intentionally tiny and internal.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_lrc.c`
- Purpose: extensive live-selftest coverage for logical ring contexts: default context image layout, fixed register offsets, live state capture, GPR clearing, timestamp save/restore, context isolation, workaround batch placement, corruption recovery, and runtime accounting.
- Important symbols/configuration: `create_scratch()`, `wait_for_submit()`, `context_flush()`, and `get_lri_mask()` support most tests. `live_lrc_layout()` and `live_lrc_fixed()` compare software-generated LRC images against `engine->default_state`. `__live_lrc_gpr()`, `__lrc_timestamp()`, `__lrc_isolation()`, `__lrc_wabb_ctx()`, and `__lrc_garbage()` exercise security/correctness boundaries. `intel_lrc_live_selftests()` registers the suite behind `HAS_LOGICAL_RING_CONTEXTS()`.
- Dependencies: deep use of context-image layout macros (`CTX_*`, `LRC_STATE_OFFSET`), ring emission helpers, semaphores, SRM/LRM commands, scratch VMAs, engine heartbeat control, resets, and default-state shmem mappings.
- Integration role: this is the driver’s validation harness for the assumptions baked into context construction, save/restore behavior, preemption, per-context workarounds, and poisoned/corrupted state recovery.
- Risks: many tests depend on exact hardware context-image format and MI opcode semantics; generation-specific masking (`get_lri_mask()`), known skips (`skip_isolation()`, Gen12 timestamp exclusion), and broken-selftest guards show hardware variance is significant. Corruption tests intentionally scramble context state and can wedge/reset engines if recovery is incomplete.
- Study notes: the core conceptual split is: image-format validation (`live_lrc_layout/fixed`), live execution-state validation (`state/gpr/timestamp`), isolation/security validation (`isolation/garbage`), and workaround-batch validation (`indirect_ctx_bb`, `per_ctx_bb`).

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_migrate.c`
- Purpose: tests and benchmarks the migrate/blitter-style copy and clear paths used for memory movement between internal memory and LMEM, including CCS handling and multithreaded stress.
- Important symbols/configuration: `sizes[]` covers page, chunk, and large-object sizes. `copy()` and `clear()` are generic harnesses around `intel_migrate_copy/clear` and `intel_context_migrate_copy/clear`. `intel_context_copy_ccs()` and `intel_migrate_ccs_copy()` specifically exercise flat-CCS metadata movement. `live_emit_pte_full_ring()` targets a reserved-space regression in `emit_pte()`. `threaded_migrate()` fans out stress via kthreads.
- Dependencies: GEM object creation in LMEM or internal memory, ww locking, migrate context creation/pinning, scatterlists, request waits, spinner-based ring pressure, PAT indices, CCS size macros, and `igt_flush_test`.
- Integration role: validates both per-migrate-context and “global” migrate helpers, correctness of copied/cleared contents, metadata clearing for flat CCS objects, and throughput via `intel_migrate_perf_selftests()`.
- Risks: correctness checks sample random offsets rather than full-byte compare, so corruption can be probabilistic. CCS tests depend on object region type and flat-CCS capability. The ring-space regression test deliberately pushes near-full-ring conditions around `emit_pte()`.
- Study notes: start with `copy()`/`clear()` for the common harness, then compare `__migrate_*` vs `__global_*`. The perf tests use median-style timing by sorting five samples and reporting weighted center values.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_mocs.c`
- Purpose: verifies MOCS and L3CC register tables are programmed as expected for kernel contexts, fresh contexts, and after resets.
- Important symbols/configuration: `struct live_mocs` stores expected tables and a scratch VMA. `live_mocs_init()` uses `get_mocs_settings()` to decide whether MOCS/L3CC tables exist. `read_regs()`, `read_mocs_table()`, and `read_l3cc_table()` build SRM reads into scratch memory. `check_mocs_engine()` compares readback against expected entries.
- Dependencies: MOCS table helpers/macros, engine PM, mock-style context creation, reset helpers, and spinner-based active-reset validation.
- Integration role: confirms that context setup and reset flows preserve memory object control state across engines and reset types. `intel_mocs_live_selftests()` skips entirely if no MOCS settings are present.
- Risks: some L3CC MMIO ranges are skipped through `mcr_range()` because CS reads cannot exercise CPU-side MCR routing; that leaves a deliberate blind spot. Reset tests differ for GuC vs non-GuC engines.
- Study notes: this file is a good example of using GPU-side register reads to validate per-engine programming state without direct CPU MMIO assumptions.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rc6.c`
- Purpose: tests manual RC6 entry/exit and a context-info workaround related to RC6 behavior.
- Important symbols/configuration: `rc6_residency()` aggregates RC6/RC6p/RC6pp residency. `live_rc6_manual()` disables RC6, measures residency/power in RC0, manually parks into RC6, re-measures residency/power, and restores normal state. `__live_rc6_ctx()` emits a register store of `GEN8_RC6_CTX_INFO`; `live_rc6_ctx_wa()` checks that reading it does not force engine resets.
- Dependencies: runtime PM, RPS actual-frequency reads, RC6 control helpers, RAPL power measurement (`librapl`), request/ring helpers, and engine reset counters.
- Integration role: validates both explicit RC6 control semantics and that a specific context-info register access is safe on Gen8+.
- Risks: power-based assertions depend on RAPL availability and noise; some platforms are explicitly skipped (VLV/CHV, pre-Gen8 for ctx WA). The manual test assumes residency and energy move enough over a 1s interval to distinguish RC0 from RC6.
- Study notes: `live_rc6_manual()` is effectively a power-management integration test, not just a register readback test.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rc6.h`
- Purpose: declaration header for RC6 selftests.
- Important symbols/configuration: exports `live_rc6_ctx_wa()` and `live_rc6_manual()`.
- Dependencies: none visible beyond consumers including the header.
- Integration role: supplies the small public interface for GT selftest registration elsewhere.
- Risks: none beyond interface drift.
- Study notes: pairs with `selftest_rc6.c`; no extra configuration lives here.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_reset.c`
- Purpose: focused reset selftests for full-GT resets, engine resets, wedged-device recovery, atomic reset paths, and stolen-memory preservation during reset.
- Important symbols/configuration: `__igt_reset_stolen()` CRCs all stolen-memory pages through the GGTT error-capture slot before and after reset to detect clobber. `igt_global_reset()`, `igt_wedged_reset()`, `igt_atomic_reset()`, and `igt_atomic_engine_reset()` exercise reset entrypoints in normal and atomic contexts.
- Dependencies: runtime PM, stolen-memory/GGTT mapping, CRC32, spinner requests, global reset lock, atomic-phase helpers, and low-level reset routines (`intel_gt_reset_all_engines()`, `__intel_engine_reset_bh()`).
- Integration role: ensures reset operations neither fail to update accounting nor corrupt unreserved stolen memory, and remain callable inside the atomic contexts used by lower-level reset machinery.
- Risks: stolen-memory validation only treats pages outside `mm.stolen` allocations as “unused” and reports clobber there; reserved regions may legitimately differ. Atomic tests disable/enable tasklets and enter critical sections directly, so they are sensitive to lock ordering and BH assumptions.
- Study notes: `__igt_reset_stolen()` is the distinctive part; it checks data preservation side effects rather than just reset completion.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_ring.c`
- Purpose: pure mock selftest for ring-wrap direction math.
- Important symbols/configuration: `mock_ring()` allocates an in-memory `intel_ring` with computed wrap metadata; `check_ring_direction()`, `check_ring_step()`, and `check_ring_offset()` validate `intel_ring_direction()` across wrapped and unwrapped offsets.
- Dependencies: only core ring helpers/macros and generic kernel allocation.
- Integration role: unit-tests the arithmetic used to decide forward/backward movement around the ring, independent of live GT hardware.
- Risks: narrow scope; it validates comparison logic, not real submission or MMIO behavior.
- Study notes: useful for understanding the half-ring ambiguity rule; the test explicitly notes wrap-detection precision is limited to `ring->size / 2`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_ring_submission.c`
- Purpose: validates inter-context workaround batch emission in ring-submission mode.
- Important symbols/configuration: `create_wally()` builds a custom WA batch that writes `STACK_MAGIC` into itself. `mixed_contexts_sync()`, `double_context_sync_00()`, and `kernel_context_sync_00()` assert when the WA batch should and should not run across context transitions. `__live_ctx_switch_wa()` temporarily swaps `engine->wa_ctx.vma` with the test batch.
- Dependencies: ring-submission-only context switching, GEM/VMA setup, request waits, engine PM, and flush testing.
- Integration role: checks that WA batches run on user-context switches but not redundantly for kernel-only or same-context reuse. `intel_ring_submission_live_selftests()` gates it on `submission_method <= INTEL_SUBMISSION_RING`.
- Risks: it mutates `engine->wa_ctx.vma` during the test, so cleanup correctness matters. It skips Gen4/5 because `MI_STORE_DWORD` privilege rules would invalidate the probe.
- Study notes: the test is behavioral rather than structural: it verifies *when* the workaround executes, not its actual production contents.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rps.c`
- Purpose: comprehensive RPS selftests covering clock interval calibration, direct frequency control, measured workload scaling, interrupt delivery, power savings, and dynamic reclocking.
- Important symbols/configuration: `create_spin_counter()` builds a self-looping batch that increments CS GPRs and optionally stores them to memory; `rps_set_check()` forces a requested frequency and waits for the actual frequency to settle. `live_rps_clock_interval()`, `live_rps_control()`, `live_rps_frequency_cs()`, `live_rps_frequency_srm()`, `live_rps_interrupt()`, `live_rps_power()`, and `live_rps_dynamic()` each target a distinct RPS mechanism. `CPU_LATENCY` optionally suppresses CPU C-state noise with PM QoS.
- Dependencies: RPS/PM/RC6 internals, spinners, engine heartbeat suppression, forcewake/MMIO access, RAPL, sorting/median-like filtering, and GT clock conversion helpers.
- Integration role: validates the full stack from “can software request a freq?” to “does hardware generate up/down events?” to “does workload rate and power actually track requested frequency?”.
- Risks: many assertions are measurement-based and sensitive to throttling, firmware behavior, and platform noise; the code already tolerates some cases with warnings, skips, or `-EINTR` non-fatal diagnostics. It also overrides `rps->work.func` with `dummy_rps_work()` to isolate tests from normal policy work.
- Study notes: there are two measurement styles worth separating: CS-register sampling (`frequency_cs`) and SRM-to-memory sampling (`frequency_srm`). Both compare observed progress against actual RPS frequencies rather than just requested limits.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rps.h`
- Purpose: declaration header for RPS selftests.
- Important symbols/configuration: exports the seven live RPS test entrypoints.
- Dependencies: none visible in the header itself.
- Integration role: centralizes the callable selftest surface for RPS-related registration elsewhere.
- Risks: interface-only.
- Study notes: mirrors the major functional categories in `selftest_rps.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_slpc.c`
- Purpose: validates GuC SLPC frequency control, max/min clamping, power behavior, and cross-tile interaction under load.
- Important symbols/configuration: `slpc_set_min_freq()`, `slpc_set_max_freq()`, `slpc_set_freq()`, and `slpc_restore_freq()` wrap GuC SLPC commands and enforce a host-to-GuC settling delay (`H2G_DELAY`). `vary_min_freq()`, `vary_max_freq()`, `max_granted_freq()`, and `slpc_power()` are the core checks. `run_test()` spins workloads per engine and dispatches by `enum test_type`. `live_slpc_tile_interaction()` runs one worker per GT in parallel.
- Dependencies: GuC SLPC APIs, RPS actual/requested frequency reads, spinner workloads, GT perf-limit-reasons MMIO, RAPL power measurement, engine heartbeat suppression, and multi-GT iteration.
- Integration role: this is the SLPC analogue of the RPS tests, but specifically for GuC-managed frequency policy and its behavior across multiple GTs/tiles.
- Risks: frequency validation is delayed and approximate because control is asynchronous; the code explicitly sleeps after H2G requests. Media engines are skipped for some RP0 checks because their max differs from the primary GT. Power tests inherit the same measurement noise caveats as RPS.
- Study notes: unlike `selftest_rps.c`, this file validates the GuC-facing software control plane, including restoring `ignore_eff_freq` and original min/max bounds after each run.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_timeline.c`
- Purpose: mixed mock and live selftests for timeline/HWSP allocation, sync tracking, breadcrumb wrap/recycle behavior, and GPU-side reads of HWSP values across wraps.
- Important symbols/configuration: `hwsp_page()`, `hwsp_cacheline()`, and `selftest_tl_pin()` support HWSP allocation tests. `mock_hwsp_freelist()` stresses non-overlapping cacheline allocation. `igt_sync()` and `bench_sync()` exercise `__intel_timeline_sync_set()` / `_is_later()`. Live tests use `checked_tl_write()`, `emit_ggtt_store_dw()`, `live_hwsp_engine()`, `live_hwsp_wrap()`, `live_hwsp_read()`, and rollover tests for kernel/user timelines.
- Dependencies: timelines, requests, HWSP GGTT mappings, mock devices/timelines, randomization, shmem-backed breadcrumbs, ring command emission, software fences, engine PM, and flush helpers.
- Integration role: validates both data-structure behavior (sync map, freelist, lookup cost) and hardware-visible breadcrumb semantics, especially around seqno wrap and HWSP recycling.
- Risks: wrap tests intentionally mutate `tl->seqno` close to `UINT_MAX`, rely on precise lock choreography (`switch_tl_lock()`), and stage delayed GPU reads across wraps; these paths are sensitive to request retirement ordering and HWSP reuse bugs.
- Study notes: `live_hwsp_read()` is the most subtle piece; it proves that a GPU-side read of a timeline’s HWSP remains coherent even if the timeline wraps before that read executes.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_tlb.c`
- Purpose: validates that TLB invalidation revokes stale PTE translations for active GPU requests.
- Important symbols/configuration: `pte_tlbinv()` is the core harness: it pins a batch and one or two VMAs (`va`, `vb`), runs a spinning `MI_CONDITIONAL_BATCH_BUFFER_END` loop against one mapping, rewrites the PTE to another backing store, then calls a supplied invalidate function and expects the loop to terminate. `mem_tlbinv()` iterates engines, VM page sizes, and invalidate lengths. `tlbinv_full()` wires the test to `intel_gt_invalidate_tlb_full()`.
- Dependencies: PPGTT creation, VMA pin/unbind, direct page-table insertion via `vm->insert_entries()`, request emission, LMEM vs SMEM object creation, random offset selection, and page-size/runtime-info helpers.
- Integration role: provides a live proof that the GT-wide TLB invalidation path actually makes in-flight GPU memory references observe new mappings.
- Risks: the test directly overwrites VMA node state (`vb->node = va->node`) to force same-PTE replacement, which is intentionally invasive. It also depends on engine/class-specific behavior of `MI_CONDITIONAL_BATCH_BUFFER_END`, especially the Gen8 VCS note about double-DWORD comparison.
- Study notes: the central idea is “spin on old translation, rewrite PTE, invalidate, ensure completion”; that makes this file a strong reference for how i915 tests mapping coherency rather than mere CPU page-table updates.
