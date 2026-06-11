# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio_context.c

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio_context.c`
Purpose: save/restore/switch engine MMIO context when scheduling engines between host and vGPUs, including special handling for inhibit contexts, TLB invalidate MMIO, and gen9 MOCS/L3CC state.

Important symbols/configuration: `struct engine_mmio`, `gen8_engine_mmio_list`, `gen9_engine_mmio_list`, `intel_gvt_switch_mmio()`, `intel_gvt_init_engine_mmio_context()`, `intel_vgpu_restore_inhibit_context()`, `is_inhibit_context()`. Gen9-specific caches are in static `gen9_render_mocs`. `gen8_tlb_mmio_offset_list` defines per-engine invalidate registers.

Dependencies/integration: depends on i915 request/ring emission helpers (`MI_LOAD_REGISTER_IMM`, `intel_ring_begin`, `emit_flush`), scheduler ownership switching, uncore raw register access, and `vgpu_vreg` as the saved MMIO image. `sched_policy.c` calls `intel_gvt_switch_mmio()` when a vGPU stops owning an engine.

Risks: correctness is tightly coupled to engine register lists and context image semantics. The `in_context` distinction is critical on gen9; wrong classification causes double-restore or missed restore. Static `gen9_render_mocs` cache is global, so initialization assumptions matter. Forcewake coverage is manual.

Study notes: main mental model is “tracked engine registers are part of execution context switching, but some are restored by context images and some by explicit MMIO writes.” The inhibit-context path shows how GVT patches state by emitting LRI commands into the request stream.
