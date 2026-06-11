# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ring.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ring.h`
- Purpose: public ringbuffer helper API for legacy i915 ring submission. It exposes ring allocation/pinning, command emission entrypoints, and invariant checks used while building `i915_request` command streams.
- Important symbols: `intel_engine_create_ring()`, `intel_ring_begin()`, `intel_ring_update_space()`, `intel_ring_pin()/unpin()`, `intel_ring_reset()`, `intel_ring_get()/put()`, `intel_ring_advance()`, `intel_ring_wrap()`, `intel_ring_offset_valid()`, `intel_ring_set_tail()`, `__intel_ring_space()`.
- Key constraints: ring offsets must stay strictly within `ring->size`, be 8-byte aligned, and avoid programming `RING_TAIL` into the same cacheline as `RING_HEAD` with `tail < head`; `__intel_ring_space()` always reserves one cacheline.
- Dependencies: `i915_request`, `intel_ring_types.h`, `i915_gem.h` for `GEM_BUG_ON`, and low-level macros like `IS_ALIGNED`, `READ_ONCE`, `typecheck`.
- Integration role: the inline checks make request construction and MMIO tail updates safer; `intel_ring_advance()` is intentionally a no-op marker that verifies emitted dword counts match reserved space.
- Risks/study notes: many correctness guarantees are debug-assert only; callers must maintain `emit`, `head`, and `tail` coherently. The cacheline rule is hardware-specific and central to understanding later tail/head math.
