# Research: sources/bpf-next/drivers/gpu/drm/pl111/pl111_display.c

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_display.c`
- Purpose: implements the PL111 display pipe, IRQ/vblank handling, mode validation, atomic plane checks, enable/disable/update sequencing, and a custom clock-divider clock.
- Important symbols:
  - `pl111_irq()` handles `CLCD_IRQ_NEXTBASE_UPDATE`, forwards vblank, and clears interrupt status.
  - `pl111_mode_valid()` enforces optional memory-bandwidth limits derived from mode timing and framebuffer depth.
  - `pl111_display_check()` validates 16-pixel horizontal granularity, DMA base alignment, pitch matching visible width, and forces full mode change if framebuffer format changes.
  - `pl111_display_enable()` programs timing registers, sync/polarity bits, grayscale behavior, bridge timing compensation, pixel-format-specific control bits, powers panel in two stages, and enables vblank support when available.
  - `pl111_display_update()` writes next framebuffer base and arms/sends pending vblank events.
  - `pl111_clk_div_*()` exposes the CLCD divider as a common-clock provider backed by `CLCD_TIM2`.
  - `pl111_display_init()` wires the simple display pipe and optional vblank hooks.
- Dependencies/configuration:
  - Uses DRM simple KMS helpers, DMA framebuffer helpers, common clock framework, connector/bridge bus flags, and variant metadata from `pl111_drm.h`.
  - Behavior changes with variant flags such as `broken_clockdivider`, `broken_vblank`, `st_bitmux_control`, `external_bgr`.
- Integration role:
  - This is the main display-engine implementation used by the PL111 driver core.
  - Abstracts enough variant behavior to let one pipe implementation serve PL110/PL111/ST derivatives.
- Risks:
  - Pixel-format mapping is variant-sensitive; wrong `CNTL_*` combinations can swap channels or select unsupported bus packing.
  - `TIM2` is shared between enable path and clock framework, hence the dedicated `tim2_lock`.
  - Format changes are only considered safe through full mode re-enable.
- Study notes:
  - The bridge `setup_time_ps` inversion of `TIM2_IPC` is a notable hardware workaround.
  - Clock-divider math uses encoded divider fields where bypass is represented by `TIM2_BCD`.
