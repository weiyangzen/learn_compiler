# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_pvinfo.h

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pvinfo.h`
- Purpose: virtualization/shared-page definitions for guest/host communication around vGT/pvinfo.
- Important symbols/configuration: fixed MMIO page location `VGT_PVINFO_PAGE`, `VGT_MAGIC`, protocol version, guest-to-vGPU notification enum `vgt_g2v_type`, capability bits like `VGT_CAPS_FULL_PPGTT`, and packed shared structure `struct vgt_if`.
- Integration role: maps a one-page shared ABI in MMIO space, including ballooned resource windows, display ownership readiness, PDP values, and execlist context descriptors.
- Risks: this is binary layout code. `struct vgt_if` is `__packed`, offset-sensitive, and coupled to host-side emulation; even small field changes would break guest/host ABI. Comments indicate reserved/padded regions that must remain stable.
- Study notes: treat as an ABI description, not ordinary internal state. `vgtif_offset()` and `vgtif_reg()` show how fields become MMIO offsets.
