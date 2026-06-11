# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/vgpu.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/vgpu.c`
- Purpose: vGPU lifecycle management: type enumeration, activation/deactivation, creation/destruction, resource setup, submission setup, and reset flows.
- Important symbols: `populate_pvinfo_page()`, `intel_gvt_init_vgpu_types()`, `intel_gvt_create_vgpu()`, `intel_gvt_destroy_vgpu()`, `intel_gvt_reset_vgpu_locked()`, plus static `intel_vgpu_configs[]` describing supported vGPU profiles.
- Dependencies/integration: ties together MMIO, GTT, display, opregion, scheduler policy, debugfs, submission, and resource allocation. Uses `idr` for vGPU IDs and populates para-virtual info (`vgt_if`) registers.
- Risks: reset path is broad and stateful; correctness depends on exact ordering of scheduling stop, idle wait, submission reset, PPGTT invalidation, MMIO/display/resource reset. Type creation depends on aperture/hidden GM calculations and fixed config table assumptions.
- Study notes: creation path is staged with structured unwind labels; reset path distinguishes DMLR vs GT reset and is important for reuse/security semantics.
