# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/interrupt.h

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/interrupt.h`
Purpose: public IRQ emulation definitions for the GVT subsystem.

Important symbols/configuration: `enum intel_gvt_event_type` enumerates all modeled engine/display/PCH/PCU events; `struct intel_gvt_event_info` binds each event to a register bit/group/handler; `struct intel_gvt_irq` is the per-device interrupt emulation state; `struct intel_gvt_irq_ops` abstracts platform logic. `INTEL_GVT_IRQ_BITWIDTH` is fixed at 32.

Dependencies/integration: consumed by `interrupt.c` and referenced by MMIO handlers in `handlers.c` and other GVT code when generating virtual events.

Risks: event enum and mapping tables must stay aligned; unused enum values still shape ABI-like internal indexing. The prototypes `gvt_ring_id_to_*` are declared here but not implemented in the visible subset, so their consumers live elsewhere.

Study notes: this header is the minimal semantic map for understanding which guest-visible events exist and how GVT groups them.
