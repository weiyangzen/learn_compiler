# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_lrc.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_lrc.c`
- Purpose: extensive live-selftest coverage for logical ring contexts: default context image layout, fixed register offsets, live state capture, GPR clearing, timestamp save/restore, context isolation, workaround batch placement, corruption recovery, and runtime accounting.
- Important symbols/configuration: `create_scratch()`, `wait_for_submit()`, `context_flush()`, and `get_lri_mask()` support most tests. `live_lrc_layout()` and `live_lrc_fixed()` compare software-generated LRC images against `engine->default_state`. `__live_lrc_gpr()`, `__lrc_timestamp()`, `__lrc_isolation()`, `__lrc_wabb_ctx()`, and `__lrc_garbage()` exercise security/correctness boundaries. `intel_lrc_live_selftests()` registers the suite behind `HAS_LOGICAL_RING_CONTEXTS()`.
- Dependencies: deep use of context-image layout macros (`CTX_*`, `LRC_STATE_OFFSET`), ring emission helpers, semaphores, SRM/LRM commands, scratch VMAs, engine heartbeat control, resets, and default-state shmem mappings.
- Integration role: this is the driver’s validation harness for the assumptions baked into context construction, save/restore behavior, preemption, per-context workarounds, and poisoned/corrupted state recovery.
- Risks: many tests depend on exact hardware context-image format and MI opcode semantics; generation-specific masking (`get_lri_mask()`), known skips (`skip_isolation()`, Gen12 timestamp exclusion), and broken-selftest guards show hardware variance is significant. Corruption tests intentionally scramble context state and can wedge/reset engines if recovery is incomplete.
- Study notes: the core conceptual split is: image-format validation (`live_lrc_layout/fixed`), live execution-state validation (`state/gpr/timestamp`), isolation/security validation (`isolation/garbage`), and workaround-batch validation (`indirect_ctx_bb`, `per_ctx_bb`).
