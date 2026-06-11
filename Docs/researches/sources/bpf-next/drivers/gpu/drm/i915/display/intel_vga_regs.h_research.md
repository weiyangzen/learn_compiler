# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga_regs.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga_regs.h`
- Purpose: register and bitfield definitions for VGA control registers on legacy, VLV/CHV, and CPU display blocks.
- Important symbols/configuration: `VGACNTRL`, `VLV_VGACNTRL`, `CPU_VGACNTRL`, `VGA_DISP_DISABLE`, pipe select masks, palette/border/centering bits, throttling masks.
- Dependencies: relies on register helper macros from `intel_display_reg_defs.h`.
- Integration role: primarily used by `intel_vga.c` to read pipe ownership and force VGA plane disable.
- Risks: many bits are generation-specific (`pre-ilk`, `pre-ivb`, `chv`, `ilk+`); misuse across generations would silently program unrelated functionality.
- Study notes: only a small subset is actively used in the visible code (`VGA_DISP_DISABLE`, pipe-select bits), but the extra definitions suggest this header also supports broader VGA debug/sanitize code outside this subset.
