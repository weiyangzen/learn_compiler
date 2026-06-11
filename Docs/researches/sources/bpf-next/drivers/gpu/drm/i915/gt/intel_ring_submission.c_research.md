# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ring_submission.c

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ring_submission.c`
- Purpose: implementation of legacy ringbuffer submission for pre-execlists engines, including engine bring-up, reset/recovery, context switching, request emission preamble, engine-class-specific setup, and lifetime management.
- Important symbols/configuration: `xcs_resume()`, `reset_prepare()/rewind()/cancel()`, `ring_context_ops`, `switch_mm()`, `mi_set_context()`, `clear_residuals()`, `switch_context()`, `ring_request_alloc()`, `intel_ring_submission_setup()`. `LEGACY_REQUEST_SIZE` is a heuristic reserve for request preambles.
- Engine programming flow: status page setup (`set_hwsp`, `ring_setup_status_page`), optional PPGTT programming (`set_pp_dir`, `load_pd_dir`), ring restart via `RING_HEAD/TAIL/CTL/START`, then request submission by MMIO tail write. Gen6 BSD has a specialized tail-update WA path in `gen6_bsd_submit_request()`.
- Context model: one global engine ring is reused by contexts; per-context state lives in `ce->state` when `engine->context_size` is nonzero. `ring_context_pre_pin()` may initialize default state and pin alias PPGTT; `ring_context_reset()` clears `CONTEXT_VALID_BIT` and rewinds ring emit state.
- Dependencies: heavy coupling to `intel_engine_cs`, `i915_request`, `intel_context`, `intel_timeline`, GGTT/PPGTT VM code, engine-specific emit helpers from `gen2/gen4/gen6/gen7`, breadcrumbs, reset, IRQ, mitigations, and shmem-backed context images.
- Integration role: this file wires legacy engines into the generic engine/request/context framework by filling `engine` ops, installing IRQ handlers, attaching the shared ring/timeline, and constructing context-switch and flush packets before user payload.
- Risks: reset and resume paths rely on delicate MMIO ordering and empirically chosen delays; multiple platform WAs are encoded inline. `reset_rewind()` intentionally skips/replays requests after hangs, so logical GPU state recovery is best-effort and context corruption remains possible.
- Study notes: start with `intel_ring_submission_setup()`, then follow `setup_common()` plus per-class `setup_*()`, then `ring_request_alloc()` and `switch_context()`. `mi_set_context()` is the key packet builder for legacy logical context switching.
