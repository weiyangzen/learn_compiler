## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem_gtt.c`
Purpose: large GTT/VM selftest suite for mock GGTT, live GGTT, and PPGTT paths. It stresses address-space allocation, fixed pinning, hole walking/filling, page-table growth/shrink, misalignment handling, and low-level GGTT page insertion.

Important symbols/configuration: `fake_dma_object()` builds shrinkable fake GEM objects backed by synthetic SG tables; hole exercisers (`fill_hole`, `walk_hole`, `pot_hole`, `drunk_hole`, `lowlevel_hole`) probe allocator behavior; shrink tests use `vm->fault_attr` fault injection; `misaligned_pin()` validates size/node expansion against page-size constraints; `igt_gtt_reserve()` and `igt_gtt_insert()` test `i915_gem_gtt_reserve/insert`; entry points are `i915_gem_gtt_mock_selftests()` and `i915_gem_gtt_live_selftests()`.

Dependencies/integration: tightly coupled to `i915_address_space`, `i915_vma`, `i915_ppgtt`, GGTT MM state, runtime PM, mock device/ggtt helpers, and selftest wrappers like `i915_subtests()`/`i915_live_subtests()`.

Risks: many tests deliberately push ENOMEM/ENOSPC/shrinker paths and assume cleanup is exact; fake SG construction uses huge chunks up to `BIT(31)` and could expose overflow/regression bugs; `exercise_ggtt()` explicitly restarts after manipulating `drm_mm` because hole lists may be invalidated.

Study notes: this file is the best map of i915 VM invariants: fixed-offset pinning must preserve `vma->node`, misaligned LMEM/GGTT bindings may expand VMA/node size, and page-table allocation must survive deadlock backoff (`-EDEADLK`) and shrinker interference.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_live_selftests.h`
Purpose: declarative registry of live selftests.

Important symbols/configuration: `selftest(name, function)` macro list defines ordered live test IDs and module-parameter names via inclusion in `i915_selftest.c`; `sanitycheck` is first, `late_gt_pm` explicitly last.

Dependencies/integration: consumed multiple times by macro re-inclusion to build enums, dispatch tables, and module params.

Risks: order is semantic; renaming/reordering affects parameter names and execution sequence.

Study notes: this is not executable logic, but it is ABI-like for selftest selection and ordering.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_mock_selftests.h`
Purpose: declarative registry of mock selftests.

Important symbols/configuration: same `selftest(name, function)` pattern as live tests; includes mock suites such as `objects`, `vma`, `gtt`, `memory_region`.

Dependencies/integration: included by `i915_selftest.c` to generate enums, tables, and per-subtest module parameters.

Risks: ordering matters for setup assumptions and reproducibility.

Study notes: this header defines the mock-only execution surface; useful for mapping which subsystems have pure-software coverage.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_perf.c`
Purpose: live perf/observability selftests for OA/perf stream setup and NOA-related GPU behavior.

Important symbols/configuration: `alloc_empty_config()` injects a dummy OA metric into `metrics_idr`; `test_stream()` opens a perf stream using render engine and a format keyed on `GRAPHICS_VER`; `live_noa_delay()` measures CPU/GPU delay around `stream->noa_wait`; `live_noa_gpr()` checks that NOA delay programming does not clobber GPR state or misuse context scratch; exported entry is `i915_perf_live_selftests()`.

Dependencies/integration: depends on `i915_perf`, OA config refcounting, `intel_engine_lookup_user`, render request emission, status page reads/writes, and `i915_live_subtests()`.

Risks: render-engine-only assumptions, format selection is hardware-version-sensitive, and timing thresholds are heuristic (`3/4x` to `3/2x` expected). Failures may indicate perf programming bugs or general request execution instability.

Study notes: valuable for understanding how perf streams are bootstrapped without userspace and how NOA delay interacts with command submission/state save-restore.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_perf_selftests.h`
Purpose: registry of perf-oriented selftests.

Important symbols/configuration: lists `engine_cs`, `request`, `migrate`, and `region` perf suites.

Dependencies/integration: macro-expanded by `i915_selftest.c` into enums, dispatch tables, and module params.

Risks: test names become user-visible selectors.

Study notes: separates throughput/latency benchmarking suites from correctness-only live/mock suites.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_random.c`
Purpose: small randomization utility layer used by many selftests.

Important symbols/configuration: `i915_prandom_u64_state()` composes two `u32` draws; `i915_prandom_shuffle()` is in-place Fisher-Yates using a 128-byte stack temp; `i915_random_order()` allocates and shuffles `[0..count)`; `igt_random_offset()` picks an aligned random range location with overflow/assert guards.

Dependencies/integration: uses kernel PRNG state, math helpers, and `range_overflows`; heavily reused by GTT, request, syncmap, and memory-region tests.

Risks: `i915_prandom_shuffle()` silently bails if element size exceeds 128 bytes; `igt_random_offset()` uses `BUG_ON`, so invalid caller ranges are fatal in test context.

Study notes: central for reproducing randomized failures when paired with `i915_selftest.random_seed`.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_random.h`
Purpose: public interface and seed macros for selftest random utilities.

Important symbols/configuration: `I915_RND_STATE` seeds from global `i915_selftest.random_seed`; `I915_RND_SUBSTATE` derives nested deterministic states; inline `i915_prandom_u32_max_state()` provides bias-free bounded `u32`.

Dependencies/integration: includes `../i915_selftest.h`, so global selftest config drives all randomized suites.

Risks: shared global seed means accidental reseeding would hurt reproducibility.

Study notes: this header explains why selftest failures can usually be replayed with `st_random_seed=`.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_request.c`
Purpose: massive request-subsystem test and benchmark file covering mock correctness, live request execution/cancellation, cross-engine ordering, breadcrumb stress, and performance latency/throughput measurement.

Important symbols/configuration: mock tests include `igt_add_request`, `igt_wait_request`, `igt_fence_wait`, `igt_request_rewind`, `mock_breadcrumbs_smoketest`; live tests include NOP/empty request timing, all-engine and sequential-engine execution, parallel-engine stress, cancellation helpers (`__cancel_*`), and live breadcrumb stress; perf tests measure semaphore response, idle/busy dispatch, inter-request/context-switch/preemption/completion latency, plus engine-series/parallel throughput.

Dependencies/integration: deep coupling to `i915_request`, `intel_context`, engine PM, heartbeat control, status page timestamps, spinners, live/mock contexts, `igt_live_test`, runtime PM, and scheduler/request submission internals.

Risks: many tests assume specific engine capabilities (`can_store_dword`, preemption, per-engine timestamps, reset support). Wedge/reset paths are intentionally exercised; a regression may leave GT wedged and abort later suites. Performance outputs are informational but use real request machinery.

Study notes: this file is the primary behavioral reference for request lifecycle invariants: submission ordering, fence signaling, cancellation semantics across inactive/active/completed/hung requests, and what latency components i915 considers worth measuring.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_selftest.c`
Purpose: core selftest runner, registry expansion site, filter handling, setup/teardown helpers, timeout/random-seed plumbing, and module parameters.

Important symbols/configuration: global `i915_selftest`; macro inclusion of `i915_*_selftests.h` builds enums and `struct selftest` tables; `__run_selftests()` seeds randomness, sets default enabled tests, and runs selected suites; `apply_subtest_filter()` parses `st_filter` tokens with optional `caller/name` and `!` exclusion; exported runners are `i915_mock_selftests`, `i915_live_selftests`, `i915_perf_selftests`; `__i915_subtests()` is the generic subtest harness used by subsystem files.

Dependencies/integration: touches GT idle/wedge checks, GSC/HuC wait flows, runtime PM, flush/drain helpers, and module parameter infrastructure.

Risks: macro-generated module param names embed source line numbers, so edits can rename knobs; filter parsing is permissive but string-based; live/perf runners wait for firmware-side initialization and may delay test startup significantly.

Study notes: this file defines the execution model: whole-suite enable flags, per-subtest booleans, reproducible randomness, timeout policy, and standard live teardown via `igt_flush_test()` plus freed-object draining.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_sw_fence.c`
Purpose: mock selftests for the software-fence dependency graph and completion model.

Important symbols/configuration: helper alloc/free wrappers create `i915_sw_fence` objects with `fence_notify`; tests cover self-completion, DAG cycle detection, simple chains/fans (`AB`, `ABC`, `AB_C`, `C_AB`), long chains, workqueue IPC signaling, timed fences, and wrapping `dma_fence` with timeout/no-timeout semantics.

Dependencies/integration: depends on `i915_sw_fence` APIs, timed fence helpers from `i915_selftest.h`, workqueues/completions, and minimal mock `dma_fence_ops`.

Risks: some behavior is config-dependent (`CONFIG_DRM_I915_SW_FENCE_CHECK_DAG`); timeout tests depend on jiffies rounding and deliberately tolerate scheduling variance.

Study notes: good entry point for understanding how i915 layers a waitable dependency graph over plain software and DMA fences.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_syncmap.c`
Purpose: exhaustive mock tests for `i915_syncmap`, the compressed radix-like context→seqno tracking structure.

Important symbols/configuration: pretty-printer `i915_syncmap_print_to_buf()` dumps tree shape; tests validate init/free, single insert, joins above/below, neighbor packing into one leaf, compaction properties, and randomized insert/lookup/update behavior; helpers inspect leaf seqnos and bitmap/population invariants.

Dependencies/integration: uses internal syncmap helpers/macros such as `__sync_child`, `__sync_seqno`, `KSYNCMAP`, `SHIFT`, and random utilities.

Risks: relies on internal structure layout, so changes to compression/branching rules will require synchronized test updates; random test compares `seqno_later` expectations and can catch wraparound mistakes.

Study notes: this is effectively specification-by-test for syncmap topology and seqno ordering semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_vma.c`
Purpose: mock and live tests for VMA creation, pinning semantics, remapped/rotated views, and partial views.

Important symbols/configuration: `checked_vma_instance()` validates `i915_vma_instance()`/`i915_vma_compare()` consistency; `igt_vma_create()` cross-produces objects and contexts; `igt_vma_pin1()` enumerates valid/invalid GGTT pin modes; `igt_vma_rotate_remap()` and `igt_vma_partial()` verify synthetic SG layouts and view lookup reuse; live `igt_vma_remapped_gtt()` writes through remapped/rotated GGTT mappings and validates backing object contents.

Dependencies/integration: uses mock contexts/GGTT, VMA pin/unbind paths, rotated/remapped plane metadata, GGTT iomaps, and runtime PM for live mapping.

Risks: these tests codify subtle size/node expectations for alternate views; failures may come from SG construction, VMA caching, or mapping aliasing. The live remap test assumes mappable GGTT aperture.

Study notes: strong reference for how i915 models non-normal views and when `vma->pages` may intentionally differ from `obj->mm.pages`.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_atomic.c`
Purpose: defines standard atomic-context phases used by tests that need to run code with preemption, softirqs, or hard IRQs disabled.

Important symbols/configuration: private begin/end pairs wrap `preempt_disable`, `local_bh_disable`, and `local_irq_disable`; exported table is `igt_atomic_phases[]`.

Dependencies/integration: paired with `igt_atomic.h`; intended as reusable test scaffolding.

Risks: misuse can extend critical sections too long in selftests.

Study notes: tiny utility, but it standardizes “run this in progressively harsher atomic contexts”.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_atomic.h`
Purpose: interface for atomic-phase helpers.

Important symbols/configuration: `struct igt_atomic_section` names a phase plus begin/end hooks; exports `igt_atomic_phases`.

Dependencies/integration: consumed by tests that iterate across atomicity levels.

Risks: none beyond callers respecting begin/end pairing.

Study notes: simple descriptor header.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_flush_test.c`
Purpose: post-test safety check that all GTs go idle and no GT is wedged.

Important symbols/configuration: `igt_flush_test()` scans all GTs, notes max engine preempt timeout, waits up to `2x` that timeout for idle, wedges GT on timeout, and reports callsite via `__builtin_return_address(0)`.

Dependencies/integration: used broadly in live teardown paths and explicit post-test checks.

Risks: timeout heuristic is empirical; a failure here usually means prior test leaked GPU work or deadlocked submission.

Study notes: this is the standard “system still healthy?” gate for live tests.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_flush_test.h`
Purpose: header for `igt_flush_test()`.

Important symbols/configuration: forward declaration of `struct drm_i915_private` and function prototype only.

Dependencies/integration: imported by many selftest files.

Risks: none.

Study notes: small shared utility header.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_live_test.c`
Purpose: reusable begin/end wrapper for live tests that need pre/post idle and reset-detection guarantees.

Important symbols/configuration: `igt_live_test_begin()` records global and per-engine reset counters after forcing all GTs idle; `igt_live_test_end()` runs `igt_flush_test()` and compares reset counters to detect unexpected GPU/engine resets.

Dependencies/integration: depends on GT iteration, reset counters in `gpu_error`, and flush helper.

Risks: only detects resets that increment the tracked counters; used as a correctness fence around more invasive live suites.

Study notes: this is the canonical guardrail for tests that must prove “no hidden reset happened”.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_live_test.h`
Purpose: interface for live-test wrappers.

Important symbols/configuration: `struct igt_live_test` stores `i915`, caller/name strings, and reset counters indexed by GT/engine; exports `igt_live_test_begin/end`.

Dependencies/integration: sized by `I915_MAX_GT` and `I915_NUM_ENGINES`.

Risks: counter arrays encode engine/GT dimensions at compile time.

Study notes: compact state carrier for reset-aware tests.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_mmap.c`
Purpose: helper to mmap i915 GEM vma-offset nodes inside selftests.

Important symbols/configuration: `igt_mmap_offset_with_file()` looks up exact vma-offset nodes, temporarily grants access with `drm_vma_node_allow`, performs `vm_mmap`, then revokes; `igt_mmap_offset()` obtains a mock DRM file first.

Dependencies/integration: relies on DRM VMA offset manager APIs, mock file creation, and `vm_mmap`.

Risks: assumes exact lookup by page-based offset/size; temporary access grant must always be revoked.

Study notes: useful when tests need to exercise userspace-style mmap without real userspace.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_mmap.h`
Purpose: prototypes for mmap helpers.

Important symbols/configuration: exposes both implicit-file and explicit-file variants.

Dependencies/integration: shared by tests that need GEM mmap emulation.

Risks: none in header itself.

Study notes: minimal interface wrapper.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_reset.c`
Purpose: small reset-control helpers for selftests.

Important symbols/configuration: `igt_global_reset_lock/unlock()` acquire global and per-engine reset backoff bits manually; `igt_force_reset()` wedges then triggers `intel_gt_reset()` and reports whether GT recovered.

Dependencies/integration: manipulates `gt->reset.flags/queue` directly and depends on engine enumeration.

Risks: highly intrusive; misuse can deadlock/reset-interfere with concurrent paths. Intended for controlled selftest use only.

Study notes: exposes the lowest-level reset gating visible in this subset.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_reset.h`
Purpose: header for reset helpers.

Important symbols/configuration: prototypes for reset lock/unlock and forced reset.

Dependencies/integration: used by reset-focused tests elsewhere.

Risks: none in the declaration layer.

Study notes: straightforward API surface.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_spinner.c`
Purpose: reusable GPU spinner primitive that submits a self-looping batch and tracks start via per-request seqno writes.

Important symbols/configuration: `igt_spinner_init()` allocates HWS and batch objects; `igt_spinner_pin()` pins/maps them in a context VM; `igt_spinner_create_request()` emits a batch that stores request seqno then loops back to itself; `igt_spinner_end()` patches first instruction to `MI_BATCH_BUFFER_END`; `igt_wait_for_spinner()` waits until HWS seqno passes the request seqno.

Dependencies/integration: depends on GEM object pin/map, VMA activation, engine command encodings across generations, and request creation.

Risks: command encoding branches on graphics version; failure to end/fini cleanly can leave a long-running batch. Many request tests rely on this helper for deterministic “active request” state.

Study notes: central utility for hang/cancel/preemption testing.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_spinner.h`
Purpose: spinner API and state definition.

Important symbols/configuration: `struct igt_spinner` stores GT, objects, pinned VMAs, mapped batch pointer, and seqno buffer; exports init/pin/fini/create/end/wait helpers.

Dependencies/integration: ties together GEM, context, request, and selftest layers.

Risks: callers must honor lifecycle: init → pin/create_request → end/fini.

Study notes: small header, but the struct fields reveal how spinner state is represented.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_memory_region.c`
Purpose: mock/live/perf tests for memory-region allocation policy, contiguity, IO aperture behavior, LMEM creation/clearing, CPU/GPU read-write correctness, and memcpy bandwidth.

Important symbols/configuration: mock tests cover fill, reserve, contiguous allocations, non-power-of-two buddy regions, max SG segment splitting, and IO-size partitioning; live tests cover LMEM object creation at various page sizes, CPU-cleared allocation semantics, GPU writes via migrate/copy contexts, and CPU writes; perf test `_perf_memcpy()` benchmarks copy methods across all memory-region/type pairs.

Dependencies/integration: couples region allocator/buddy manager, GEM region/LMEM objects, TTM buddy resources, migrate engine helpers, mock region/device/file/context utilities, and selftest random/flush helpers.

Risks: many tests assume LMEM exists or specific mapping capabilities; region reservation and contiguous-allocation logic are sensitive to fragmentation and page-size alignment; perf numbers are informational and hardware-dependent.

Study notes: this file is the clearest visible spec for i915 memory-region expectations: contiguous vs non-contiguous semantics, mappable-IO partitioning, SG segment limits, and LMEM correctness from both CPU and GPU paths.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_scheduler_helpers.c`
Purpose: helper utilities for scheduler/reset-oriented selftests.

Important symbols/configuration: `intel_selftest_find_any_engine()` returns the first engine; `intel_selftest_modify_policy()` snapshots engine policy then applies either fast-reset mode or no-hangcheck mode, optionally pushing updates through GuC global policies; `intel_selftest_restore_policy()` reverts saved state; `intel_selftest_wait_for_rq()` waits up to 10s for request completion/reset.

Dependencies/integration: touches engine flags, engine properties (`timeslice_duration_ms`, `preempt_timeout_ms`), `i915->params.reset`, GuC policy update, and request wait APIs.

Risks: mutates global/engine scheduling policy in place; callers must restore state or later tests may run under altered scheduling/reset parameters.

Study notes: this file documents the test-time scheduler knobs the i915 selftest code considers safe to override, especially for accelerating reset/preemption scenarios.
