# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ring_types.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ring_types.h`
- Purpose: defines `struct intel_ring`, the in-memory state for a GPU ringbuffer, plus cacheline constants used by ring space/tail rules.
- Important fields: `ref`, `vma`, `vaddr`, `pin_count`, `head`, `tail`, `emit`, `space`, `size`, `wrap`, `effective_size`.
- Semantics: `head` loosely tracks hardware `RING_HEAD`; `tail` is software’s next programmed tail; `emit` advances during request construction. `pin_count` is atomic because both shared engine rings and per-context rings exist in the wider subsystem.
- Dependencies: only basic kernel types plus forward declaration of `i915_vma`.
- Integration role: this is the shared state consumed by `intel_ring.h` helpers and ring submission/timeline/request code.
- Risks/study notes: `size` must be power-of-two for wrapping math elsewhere. `wrap` is part of the ring direction calculation and worth tracing where initialized.
