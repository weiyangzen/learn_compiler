# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio.h

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio.h`
Purpose: MMIO emulation interface and device-family flag definitions.

Important symbols/configuration: device masks `D_BDW`, `D_SKL`, `D_KBL`, `D_BXT`, `D_CFL` and grouped aliases like `D_SKL_PLUS`, `D_BDW_PLUS`; `gvt_mmio_func`; `struct intel_gvt_mmio_info`; prototypes for MMIO setup, access, and restore.

Dependencies/integration: shared contract for `handlers.c`, `mmio.c`, and any caller that needs tracked MMIO metadata or dispatch.

Risks: device-family masks are central to handler registration; adding a new platform requires careful propagation through these bitmasks and the registration code. `struct intel_gvt_mmio_info` embeds `ro_mask` semantics that callers must honor consistently.

Study notes: treat this as the schema for the MMIO subsystem: tracked offset, read/write callbacks, and per-register flags live elsewhere but revolve around this struct and these masks.
