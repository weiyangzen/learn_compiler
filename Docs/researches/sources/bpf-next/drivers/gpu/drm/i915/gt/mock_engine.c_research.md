# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/mock_engine.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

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
