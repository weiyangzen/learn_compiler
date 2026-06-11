## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds.c`
Purpose: central i915 GT/engine/context workaround registry and application engine. It builds sorted `i915_wa_list` tables, emits context-register programming into request rings, applies GT/engine MMIO workarounds directly, manages user MMIO whitelist programming, and provides verification/selftest hooks.

Important symbols/configuration:
- `wa_init_start()/wa_init_finish()` initialize and compact `i915_wa_list`; `WA_LIST_CHUNK` controls growth granularity.
- `_wa_add()` keeps workaround entries sorted by register offset and merges duplicate-register programming (`clr/set/read` accumulation).
- Helpers split MMIO styles: `wa_write_*`, `wa_masked_*`, and MCR-aware `wa_mcr_*`.
- Large platform dispatchers choose per-generation behavior: `*_ctx_workarounds_init()`, `*_gt_workarounds_init()`, whitelist builders, `rcs_engine_wa_init()`, `xcs_engine_wa_init()`, `general_render_compute_wa_init()`, `ccs_engine_wa_mode()`.
- Runtime entry points: `intel_engine_init_ctx_wa()`, `intel_engine_emit_ctx_wa()`, `intel_gt_init_workarounds()`, `intel_gt_apply_workarounds()`, `intel_engine_init_whitelist()`, `intel_engine_apply_whitelist()`, `intel_engine_init_workarounds()`, `intel_engine_verify_workarounds()`.
- Verification paths use `wa_verify()`, `wa_list_verify()`, and `engine_wa_list_verify()`; some entries deliberately skip readback by setting `read = 0`.

Dependencies:
- Deeply tied to i915 register definitions and platform macros from `i915_reg.h`, `intel_gt_regs.h`, `intel_gpu_commands.h`, `intel_gt_mcr.h`, `intel_ring.h`, `intel_gt_ccs_mode.h`.
- Uses uncore/forcewake and MCR steering APIs (`intel_uncore_*`, `intel_gt_mcr_*`), request/ring emission, engine PM pinning, scratch VMA creation, and selftest inclusion.
- Depends on engine/GT topology (`for_each_engine`, `gt->type`, engine class/flags, IP/step macros).

Integration role:
- Sits between platform identification and hardware programming. Context WAs are baked into default contexts via `MI_LOAD_REGISTER_IMM`; engine/GT WAs are replayed after reset/suspend/resume; whitelist entries configure `RING_FORCE_TO_NONPRIV`; GuC/execlists verification paths consume the same lists.
- Also carries non-official “fake workarounds” and performance tuning so they share ordering, conflict resolution, and validation machinery.

Risks:
- Very high platform-branch complexity; behavior changes by graphics IP, stepping, engine class, and GT type. Regression risk is dominated by wrong guard conditions or overlapping duplicate register programming.
- `_wa_add()` merges same-register workarounds; that is convenient but can mask conflicting intent if `clr/set` semantics are misunderstood.
- Several workarounds intentionally disable readback verification for write-only or firmware-locked registers; correctness then relies on comments/spec knowledge rather than runtime proof.
- `wa_list_srm()` skips MCR-ranged registers for ring-based verification because CS MMIO routing cannot be trusted there, so verification coverage is partial by design.

Study notes:
- The top-of-file documentation is the best map: context vs engine vs GT vs whitelist vs batchbuffer workaround classes.
- The dispatch functions (`__intel_engine_init_ctx_wa`, `gt_init_workarounds`, `intel_engine_init_whitelist`, `engine_init_workarounds`) show how the same WA framework is reused for different reset/persistence domains.
- `mcr_range()` and `xehp_init_mcr()/icl_wa_init_mcr()` are key if studying multi-cast register steering on newer platforms.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds.h`
Purpose: public interface for the workaround subsystem.

Important symbols/configuration:
- `intel_wa_list_free()` frees the dynamic WA array and zeroes the descriptor.
- Declares init/apply/verify functions for context WAs, GT WAs, engine WAs, and whitelist programming.

Dependencies:
- Includes `linux/slab.h` and `intel_workarounds_types.h`.
- Forward-declares `drm_i915_private`, `i915_request`, `intel_engine_cs`, `intel_gt`.

Integration role:
- Header used by GT/engine/context code to initialize and consume workaround lists without exposing implementation details from `intel_workarounds.c`.

Risks:
- API is thin; lifecycle correctness depends on callers pairing init/free/apply correctly.
- No inline guards against double-free beyond `intel_wa_list_free()` zeroing the struct.

Study notes:
- This file is mainly an ownership/lifecycle map: context WAs are emitted per request, GT/engine WAs are applied directly, whitelist programming is separate.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds_types.h`
Purpose: shared data model for workaround entries and lists.

Important symbols/configuration:
- `struct i915_wa` stores either `i915_reg_t` or `i915_mcr_reg_t`, plus `clr`, `set`, `read`, and bitfields `masked_reg` / `is_mcr`.
- `struct i915_wa_list` holds owner metadata (`gt`, `name`, `engine_name`) and dynamic array state (`list`, `count`, `wa_count`).

Dependencies:
- Includes `linux/types.h` and `i915_reg_defs.h`; forward-declares `intel_gt`.

Integration role:
- Core ABI between WA construction, application, whitelist emission, and verification code.

Risks:
- `count` vs `wa_count` distinction matters: `wa_count` counts logical additions before merges, `count` counts unique final entries. Misreading logs can be misleading.
- Union plus `is_mcr` requires disciplined access; wrong flag handling would read/write the wrong register namespace.

Study notes:
- `read` is the verification mask, not the read-modify-write mask in all cases; some entries deliberately set it to zero to skip validation.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/ivb_clear_kernel.c`
Purpose: generated Ivy Bridge clear kernel binary blob, packaged as a static `u32` instruction stream.

Important symbols/configuration:
- `static const u32 ivb_clear_kernel[]` only; no helper logic.

Dependencies:
- None visible here beyond `u32` type availability from surrounding compilation context.

Integration role:
- Likely consumed elsewhere as prebuilt GPU machine code for a clear operation; this file exists as binary tooling/source artifact rather than conventional logic.

Risks:
- Opaque data: correctness is hard to audit from source alone.
- “Generated by IGT Gpu Tools” comment indicates regeneration source is external to this file; reproducibility depends on that external toolchain.

Study notes:
- Treat this as firmware-like payload. Meaningful analysis requires the consumer and/or ISA disassembly, which is not present here.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/mock_engine.c`
Purpose: lightweight fake engine implementation for selftests, with a software queue, synthetic ring, minimal context ops, and reset/cancellation behavior.

Important symbols/configuration:
- Timeline helpers: `mock_timeline_pin()/mock_timeline_unpin()`.
- Ring/VMA setup: `create_ring_vma()`, `mock_ring()`, `mock_ring_free()`.
- Software execution queue: `first_request()`, `advance()`, timer callback `hw_delay_complete()`.
- Context ops table `mock_context_ops` wires alloc/pin/unpin/reset/destroy.
- Request/engine hooks: `mock_request_alloc`, `mock_emit_flush`, `mock_emit_breadcrumb`, `mock_submit_request`, `mock_add_to_engine`, `mock_remove_from_engine`.
- Reset flow: `mock_reset_cancel()` marks submitted/pending requests `-EIO`.
- Construction/init: `mock_engine()`, `mock_engine_init()`, plus helpers `mock_engine_flush()` and empty `mock_engine_reset()`.

Dependencies:
- Uses GEM objects/VMAs, timelines, requests, sched engine, breadcrumbs, PM init, kernel-context creation, and selftest request structures.
- Integrates with `intel_engine_cs` callback tables.

Integration role:
- Test-only backend that lets selftests exercise engine/request/context scheduling semantics without real hardware execution.

Risks:
- `mock_context_alloc()` frees `ce->engine` on timeline creation failure; within the visible code that looks suspicious because engine ownership is external and long-lived.
- `mock_engine_reset()` is a no-op, so tests relying on reset semantics must use the cancel path or custom hooks instead.
- Completion is timer/list driven, so ordering bugs in `hw_queue` or lock usage would directly skew selftest behavior.

Study notes:
- Good entry point for understanding minimum engine contract: ring allocation, request submission, active request bookkeeping, and kernel-context setup.
- `mock_remove_from_engine()` is careful about virtual-engine request migration, which hints at real-driver locking constraints.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/mock_engine.h`
Purpose: declaration surface for the mock engine used by selftests.

Important symbols/configuration:
- `struct mock_engine` embeds `struct intel_engine_cs` and adds `hw_lock`, `hw_queue`, `hw_delay`.
- Declares factory/init/flush/reset/free functions.

Dependencies:
- Includes list/spinlock/timer headers and `gt/intel_engine.h`.

Integration role:
- Allows selftest code to instantiate a fake engine with the same top-level type shape as production engines.

Risks:
- Declares `mock_engine_free()` but no definition is visible in the provided subset; callers must rely on other teardown paths or external implementation.

Study notes:
- The struct layout shows the mock layer is intentionally thin: most behavior is inherited from `intel_engine_cs`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_context.c`
Purpose: live selftests for context sizing, active-context lifetime, and remote context activity tracking.

Important symbols/configuration:
- `request_sync()` submits and waits while keeping timeline locking explicit.
- `context_sync()` waits all requests on a context timeline and flushes active barriers.
- `__live_context_size()` poisons the trailing page of a context image and checks for overwrite after context switches.
- `__live_active_context()` verifies contexts remain active until idle-barrier processing completes.
- `__live_remote_context()` checks that remote context image operations do not break idle-barrier accounting.
- Exported entry: `intel_context_live_selftests()`.

Dependencies:
- Uses engine PM, heartbeat properties, timelines, kernel/context request creation, active tracking, `igt_flush_test`, and mock/selftest infrastructure.

Integration role:
- Validates subtle context-lifetime rules that submission backends depend on: state image size accounting, deferred unpin via idle barriers, and remote fence interactions.

Risks:
- Tests are timing-sensitive (`HZ/10`, `HZ/5`) and backend-specific; some are skipped for GuC because the idle-barrier model differs.
- `live_context_size()` temporarily mutates `engine->context_size` and `default_state`; failures around restore would be disruptive, though the code restores them on the normal path.

Study notes:
- `__live_active_context()` documents the driver’s context-unpin contract well.
- `__live_remote_context()` is useful for understanding `intel_context_prepare_remote_request()` side effects on `ce->active`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine.c`
Purpose: top-level live-selftest dispatcher for engine tests.

Important symbols/configuration:
- `intel_engine_live_selftests()` currently runs only `live_engine_pm_selftests`.

Dependencies:
- Requires `i915_selftest.h` and `selftest_engine.h`.

Integration role:
- Provides a stable aggregation point even though only one engine selftest family is enabled here.

Risks:
- Minimal logic; expansion point rather than substantive code.

Study notes:
- Useful as a map of which engine-oriented selftest groups are considered active in this build subset.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine.h`
Purpose: declaration header for engine selftest groups.

Important symbols/configuration:
- Declares `live_engine_pm_selftests(struct intel_gt *gt)`.

Dependencies:
- Forward-declares `struct intel_gt`.

Integration role:
- Shared interface between dispatcher and implementation files.

Risks:
- None visible; very small contract surface.

Study notes:
- Confirms `selftest_engine_pm.c` is the active implementation behind `selftest_engine.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_cs.c`
Purpose: command-streamer performance and metadata selftests, mostly around timestamping and basic engine descriptors.

Important symbols/configuration:
- Performance helpers: `perf_begin()/perf_end()`, `timestamp_reg()`, `write_timestamp()`, `trifilter()`.
- Batch builders: `create_empty_batch()`, `create_nop_batch()`.
- Perf tests: `perf_mi_bb_start()` measures `MI_BATCH_BUFFER_START` overhead; `perf_mi_noop()` estimates 16K `MI_NOOP` batch cost.
- Mock-only validation: `intel_mmio_bases_check()` checks `intel_engines[].mmio_bases` ordering and validity.
- Entrypoints: `intel_engine_cs_perf_selftests()` and `intel_engine_cs_mock_selftests()`.

Dependencies:
- Uses ring emission, kernel contexts, VMA/object helpers, GT PM/RPS boosting, and global engine metadata tables (`intel_engines`, `engine_info`).

Integration role:
- Benchmarks low-level CS instruction costs and sanity-checks engine MMIO-base metadata used elsewhere for register addressing.

Risks:
- Perf tests assume timestamps and waits are reliable within short timeouts; noisy platforms may make results variable.
- `cmp_u32()` returns `*a - *b`; acceptable here but relies on unsigned subtraction being safe for the small compared values used in sorting.

Study notes:
- `intel_mmio_bases_check()` is a compact validator for engine descriptor tables; useful if studying how MMIO base selection varies by graphics version.
- The perf tests write results into request HWSP slots (`rq->hwsp_seqno[]`), showing one way selftests read GPU timing without extra buffers.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_heartbeat.c`
Purpose: selftests and helpers around engine heartbeat, idle-barrier flushing, and heartbeat enable/disable behavior.

Important symbols/configuration:
- Heartbeat control helpers: `reset_heartbeat()`, `st_engine_heartbeat_disable[_no_pm]()`, `st_engine_heartbeat_enable[_no_pm]()`.
- Barrier/timeline sync: `timeline_sync()`, `engine_sync_barrier()`.
- `struct pulse` wraps an `i915_active` object to observe idle-barrier retirement.
- `__live_idle_pulse()` tests that either `intel_engine_flush_barriers()` or `intel_engine_pulse()` drains barrier tasks.
- `__live_heartbeat_off()` verifies disabling heartbeat cancels scheduled work and releases systole state.
- Exported suite: `intel_heartbeat_live_selftests()`.

Dependencies:
- Uses engine PM, delayed work, `i915_active`, timeline fences, engine dump/trace facilities, and selftest wrappers.

Integration role:
- Exercises the engine heartbeat subsystem as both a liveness mechanism and a barrier-flush path.

Risks:
- Timing- and workqueue-sensitive; false negatives are possible if scheduling stalls exceed expectations.
- Helpers intentionally manipulate `heartbeat_interval_ms`; callers must restore defaults to avoid cross-test contamination.

Study notes:
- `struct pulse` is a clear example of how `i915_active` is used to model deferred completion callbacks.
- The `_no_pm` variants are important when a test wants heartbeat parked without making the engine appear artificially busy.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_heartbeat.h`
Purpose: declarations for heartbeat selftest control helpers.

Important symbols/configuration:
- Declares PM-holding and no-PM variants for disable/enable helpers.

Dependencies:
- Forward-declares `struct intel_engine_cs`.

Integration role:
- Shared utility API for other selftests that need to suppress heartbeat side effects.

Risks:
- Small surface, but misuse can leave heartbeat disabled across tests if restoration is forgotten.

Study notes:
- The split between PM and no-PM helpers matches two distinct test needs: keep engine awake vs avoid disturbing idle accounting.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_pm.c`
Purpose: engine PM selftests covering timestamp consistency, busy-time accounting, and PM wakeref behavior.

Important symbols/configuration:
- Statistics helpers: `cmp_u64()`, `trifilter()`.
- Request emitters: `emit_wait()`, `emit_store()`, `emit_srm()`.
- `__measure_timestamps()` runs a GPU request that records `RING_TIMESTAMP` and `RING_CTX_TIMESTAMP` around a controlled wait window.
- `__live_engine_timestamps()` checks wallclock vs ring timestamp and ring vs context timestamp consistency.
- `live_engine_busy_stats()` uses `igt_spinner` plus `intel_engine_get_busy_time()` to validate idle/busy accounting.
- `live_engine_pm()` stress-tests `intel_engine_pm_get_if_awake()`/async put under atomic-phase simulation.
- Entry point: `live_engine_pm_selftests()`.

Dependencies:
- Uses engine regs/commands, GT clock conversion helpers, spinner infrastructure, GT PM, RPS/heartbeat helpers, and atomic-phase test hooks.

Integration role:
- Validates that engine-local clocks and PM state accounting behave as expected under both idle and active load.

Risks:
- GuC submission needs a special wait path (`__spin_until_busier()`), showing busy stats are not synchronously updated everywhere.
- Busy/idle percentage checks use tight tolerances; marginal timing noise can matter.
- `cmp_u64()` compares pointer addresses instead of dereferenced values in the visible code, which would make median sorting of `ktime_t` samples incorrect; that is a notable apparent bug/risk in this subset.

Study notes:
- The test code doubles as documentation for how context timestamps differ from ring timestamps on Gen11.
- `live_engine_pm()` is useful for understanding intended concurrency semantics of engine wakeref acquisition from atomic contexts.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_execlists.c`
Purpose: extensive live selftest suite for execlists submission: context restore, preemption, timeslicing, request cancellation, virtual engines, semaphore chains, and reset behavior.

Important symbols/configuration:
- Submission/reset wait helpers: `wait_for_submit()`, `wait_for_reset()`, `engine_lock_reset_tasklet()`, `engine_unlock_reset_tasklet()`.
- Many focused live tests: `live_unlite_*`, `live_pin_rewind`, `live_hold_reset`, `live_error_interrupt`, `live_timeslice_*`, `live_preempt*`, `live_virtual_*`.
- Utility builders for tricky workloads: semaphore-chain emitters, rewinder requests, GPR-preservation batches, synthetic “gang” preemption chains, virtual-engine request generators.
- Uses priority manipulation via `i915_sched_attr` and direct scheduling callbacks.
- Exported suite: `intel_execlists_live_selftests()`; guarded to run only for `INTEL_SUBMISSION_ELSP`.

Dependencies:
- Pulls in engine heartbeat/reset, execlists internals, spinners, live-test helpers, GEM utilities, request/context APIs, timing helpers, and random/prime-number utilities.

Integration role:
- This is the deepest behavior testbed for legacy execlists submission. It probes correctness of rollback/lite-restore, preemption ordering, cancellation semantics, semaphore busywait preemption, virtual engine execution masks, and state preservation across sibling engines.

Risks:
- Extremely stateful and timing sensitive; many tests wedge the GT on failure by design.
- Heavy use of internal engine/execlists fields means these tests track implementation details closely; refactors can break tests even if user-facing behavior is unchanged.
- Several tests deliberately disable heartbeat or manipulate timeslice/preempt timeout properties; cleanup discipline is critical.
- Complexity is high enough that failures may be secondary effects rather than root-cause-local.

Study notes:
- Best file here for understanding execlists scheduling rules.
- `live_preempt_user()` and `preserved_virtual_engine()` are especially valuable: they verify that preemption resumes from the correct point and that per-context register state follows virtual-engine migration.
- `live_virtual_*` tests show how virtual engines layer over physical siblings while still participating in timeslicing, masks, reset, and state save/restore.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_gt_pm.c`
Purpose: GT-level PM selftests covering timestamp frequency sanity, suspend/resume, RC6/RPS/LLC related suites.

Important symbols/configuration:
- Local comparators `cmp_u64()` and `cmp_u32()` plus `measure_clocks()` for median-ish sampling.
- `read_timestamp()` handles generation-specific timestamp register differences and stale-read quirk on i965.
- `live_gt_clocks()` compares CS timestamp cycles against wallclock and GT clock conversion helpers.
- `live_gt_resume()` repeatedly suspends/resumes the GT and verifies RC6/LLC state restoration.
- Entrypoints: `intel_gt_pm_live_selftests()` and `intel_gt_pm_late_selftests()`; the late suite currently exposes only `live_rc6_ctx_wa`.

Dependencies:
- Uses engine regs, GT clock utilities, and external PM-related selftest modules `selftest_llc.h`, `selftest_rc6.h`, `selftest_rps.h`.

Integration role:
- Complements engine-local PM tests with GT-wide suspend/resume and clock-frequency validation.

Risks:
- `cmp_u64()` and `cmp_u32()` compare pointer addresses rather than values in the visible code, so sort-based median selection appears incorrect here too.
- `live_gt_resume()` intentionally exercises repeated suspend/resume; failures can wedge initialization state (`intel_gt_set_wedged_on_init`).

Study notes:
- The file is mostly a coordinator around GT clocking and external PM subtests.
- `live_gt_clocks()` is a clean example of translating raw CS timestamp deltas into nanoseconds and back for sanity checking.
