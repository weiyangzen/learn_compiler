# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/execlist.h

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/execlist.h`
- Purpose: describes execlist descriptor/status binary layouts and the vGPU-side bookkeeping structures used by the emulator.
- Important symbols: bitfield structs `execlist_ctx_descriptor_format`, `execlist_status_format`, `execlist_context_status_pointer_format`, `execlist_context_status_format`; `struct execlist_ring_context` models the first register-state dwords of a logical ring context; `struct intel_vgpu_elsp_dwords`, `intel_vgpu_execlist_slot`, and `intel_vgpu_execlist` hold queued/running state.
- Dependencies: uses `linux/types.h`, forward declarations, and `struct intel_engine_cs`/`struct intel_vgpu` from the wider driver.
- Integration role: ABI-like local schema for interpreting guest-submitted ELSP descriptors and constructing guest-visible status words.
- Risks: bitfield layout is compiler/endianness-sensitive in principle, though this is standard kernel style for tightly coupled platform code; prototypes at the end (`intel_vgpu_clean_execlist`, `intel_vgpu_init_execlist`) are not implemented in the visible `execlist.c`, so the active integration path appears to be through `intel_vgpu_execlist_submission_ops`.
- Study notes: treat these structs as hardware register overlays; understanding the ldw/udw union pairing is essential for following the status writes in `execlist.c`.
