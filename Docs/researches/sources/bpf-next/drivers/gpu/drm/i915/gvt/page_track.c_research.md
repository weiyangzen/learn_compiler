# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/page_track.c

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/page_track.c`
Purpose: per-vGPU guest page write-tracking registry layered over KVM write-protection support.

Important symbols/configuration: `intel_vgpu_find_page_track()`, `intel_vgpu_register_page_track()`, `intel_vgpu_unregister_page_track()`, `intel_vgpu_enable_page_track()`, `intel_vgpu_disable_page_track()`, `intel_vgpu_page_track_handler()`. Uses a radix tree keyed by guest frame number.

Dependencies/integration: calls `intel_gvt_page_track_add/remove()` from `kvmgt.c` to actually enable KVM write tracking, then dispatches write callbacks to GVT subsystems that registered handlers.

Risks: single handler per GFN; duplicate registration returns `-EEXIST`. On failsafe, it removes KVM write protection instead of invoking the handler, which prevents future exits but may let state drift silently. The comment typo (“tacked”, “writed”) is harmless but reflects aging code.

Study notes: this is a thin registry, not the trapping mechanism itself. Real tracking activation lives in the KVM/VFIO side; this layer just stores handlers and bookkeeping.
