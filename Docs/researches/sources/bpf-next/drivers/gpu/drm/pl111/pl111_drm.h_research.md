# Research: sources/bpf-next/drivers/gpu/drm/pl111/pl111_drm.h

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_drm.h`
- Purpose: internal PL111 header defining register offsets/bitfields, variant descriptors, and device-private state shared across PL111 driver files.
- Important symbols:
  - Register and bit macros for CLCD timing/control/IRQ/palette registers and `TIM2`/`CNTL` fields.
  - `struct pl111_variant_data` captures hardware differences: PL110 vs PL111 vs ST LCDC, BGR routing, broken clock/vblank behavior, supported formats, default fb depth.
  - `struct pl111_drm_dev_private` contains DRM object pointers, MMIO base, clock/divider state, connector/bridge/panel links, variant callbacks, and memory-bandwidth limit.
  - Prototypes: `pl111_display_init()`, `pl111_irq()`, `pl111_debugfs_init()`.
- Dependencies/integration:
  - Shared by display, debugfs, and likely variant/core driver files.
- Risks/study notes:
  - This header encodes much of the PL111 hardware ABI; variant flags are central to understanding conditionals in `pl111_display.c`.
  - `priv->ctrl`/`priv->ienb` indirection suggests some variants use different control/IRQ register locations.
