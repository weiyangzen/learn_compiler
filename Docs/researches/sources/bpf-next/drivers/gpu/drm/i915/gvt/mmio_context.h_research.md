# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio_context.h

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio_context.h`
Purpose: public interface for engine MMIO context switching/restoration.

Important symbols/configuration: prototypes for `intel_gvt_switch_mmio()`, `intel_gvt_init_engine_mmio_context()`, `is_inhibit_context()`, `intel_vgpu_restore_inhibit_context()`.

Dependencies/integration: used by scheduling/submission code that must transfer engine-specific MMIO state across vGPU/host ownership transitions.

Risks: header guard name `__GVT_RENDER_H__` is broader/misleading relative to file purpose, which may reflect historical evolution.

Study notes: this file is small but marks the seam between scheduler/submission and low-level MMIO state management.
