# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/scheduler.h

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/scheduler.h`
- Purpose: public scheduler/workload definitions for GVT submission.
- Important symbols: `struct intel_gvt_workload_scheduler`, `struct intel_shadow_wa_ctx`, `struct intel_vgpu_workload`, `struct intel_vgpu_shadow_bb`, `workload_q_head()`, plus lifecycle APIs such as `intel_vgpu_create_workload()`, `intel_vgpu_destroy_workload()`, `intel_vgpu_setup_submission()`, `intel_vgpu_select_submission_ops()`.
- Dependencies/integration: pulls in engine types plus GVT execlist/interrupt headers; this is the type contract consumed by `scheduler.c` and submission-policy code.
- Risks: `intel_vgpu_workload` aggregates many ownership domains at once (request, shadow mm, batch buffers, pending events, waitqueues, WA context), so cleanup ordering is critical.
- Study notes: this header is the quickest map of scheduler state; read it before `scheduler.c`.
