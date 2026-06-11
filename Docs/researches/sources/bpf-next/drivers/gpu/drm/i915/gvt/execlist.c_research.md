# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/execlist.c

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/execlist.c`
- Purpose: emulates execlist submission state for a vGPU, including virtual ELSP queueing, status register updates, context-status-buffer (CSB) writes, and virtual context-switch events.
- Important symbols: `context_switch_events[]` maps engine IDs to interrupt events; `switch_virtual_execlist_slot()` swaps running/pending slots; `emulate_execlist_status()` synthesizes execlist status MMIO; `emulate_csb_update()` writes CSB entries both into vGPU MMIO and guest HWSP GPA; `emulate_execlist_schedule_in()` and `emulate_execlist_ctx_schedule_out()` model preemption, lite-restore, element switch, idle/active transitions; `intel_vgpu_submit_execlist()` validates descriptors and turns them into workloads.
- Dependencies: uses `struct intel_vgpu_submission`, per-engine workload queues, guest address translation via `intel_vgpu_gma_to_gpa()`, guest memory writes via `intel_gvt_write_gpa()`, and event injection via `intel_vgpu_trigger_virtual_event()`.
- Integration role: bridges guest ELSP writes into GVT’s workload scheduler while keeping guest-visible execlist MMIO/HWSP state coherent enough for the guest driver.
- Risks: behavior is intentionally model-based, not full hardware scheduling; two-slot virtualization is strict, invalid descriptor content is rejected early, and correctness depends on external workload completion ordering matching the emulated schedule transitions.
- Study notes: read it in two passes: first the virtual slot/state machine (`running_slot`, `pending_slot`, `running_context`), then the workload lifecycle hooks (`prepare_execlist_workload`, `complete_execlist_workload`).
