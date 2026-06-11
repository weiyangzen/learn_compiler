# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_overlay.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_overlay.c`
- Purpose: legacy overlay plane implementation, including format/scaling validation, register programming, IOCTL handlers, attribute/gamma control, and parent-interface delegation for buffer pinning/interrupt recovery.
- Important symbols/config: `overlay_registers`, static polyphase coefficients, `intel_overlay_put_image_ioctl()`, `intel_overlay_attrs_ioctl()`, `intel_overlay_do_put_image()`, `overlay_cmd_reg()`, format/subsampling helpers, color-key conversion macros.
- Dependencies: DRM GEM and FourCC, MMIO register programming, `intel_parent_overlay_*()` interface, panel fitter registers for pfit-aware destination adjustment, frontbuffer tracking bits, display restore pin counter.
- Integration role: userspace-visible old overlay path outside modern universal planes. It validates source/destination geometry, programs HW overlay registers, and coordinates with a parent backend for VMA/pin/interrupt handling.
- Risks: old hardware-specific path with many format/alignment limits and manual register sequencing; uses global modeset locking; active overlay blocks gamma updates; pfit interaction is heuristic; error handling depends on parent overlay callbacks being robust.
- Study notes: two main flows matter: image submission and attribute/gamma control. Validation is front-loaded in `check_overlay_*()` helpers before `intel_overlay_do_put_image()` touches hardware.
