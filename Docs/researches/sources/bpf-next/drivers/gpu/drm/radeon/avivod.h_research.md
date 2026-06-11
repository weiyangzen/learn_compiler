# Research: sources/bpf-next/drivers/gpu/drm/radeon/avivod.h

Source group: `group-001772-671602e3b18f`
Grouped report: `Docs/researches/groups/group-001772-671602e3b18f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/avivod.h`
- Purpose: register/bitfield definitions for Avivo-era display blocks and legacy VGA interaction.
- Important symbols:
  - CRTC/display surface registers: `D1CRTC_CONTROL`, `D1CRTC_STATUS`, `D1CRTC_UPDATE_LOCK`, `D1GRPH_PRIMARY_SURFACE_ADDRESS`, and D2 equivalents.
  - VGA suppression/control: `D1VGA_CONTROL`, `D2VGA_CONTROL`, `DVGA_CONTROL_*`.
  - VGA memory/render path: `VGA_HDP_CONTROL`, `VGA_MEMORY_BASE_ADDRESS`, `VGA_RENDER_CONTROL`.
- Dependencies/configuration: consumed by low-level Radeon display code that performs direct MMIO register reads/writes.
- Integration role: acts as a hardware ABI header for Avivo/DCE display programming, especially scanout surface control and disabling legacy VGA behavior when KMS owns the display.
- Risks:
  - These are raw family-specific offsets and bit definitions; using them on the wrong generation would be unsafe.
  - The header is intentionally partial, so call sites must know when to use it versus newer Evergreen/CIK register sets.
- Study notes: the D1/D2 split mirrors separate display pipes; the VGA control bits explain why CRTC setup code explicitly zeros VGA control registers before programming scanout.
