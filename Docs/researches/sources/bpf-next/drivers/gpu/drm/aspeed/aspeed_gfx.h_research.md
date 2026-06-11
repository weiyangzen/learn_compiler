# Research: sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx.h

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx.h`
- Purpose: private header for the ASPEED platform DRM driver, defining device state plus register offsets/bitfields.
- Important symbols: `struct aspeed_gfx`, register offsets like `CRT_CTRL1`, `CRT_HORIZ0`, `CRT_ADDR`, and control macros such as `CRT_CTRL_COLOR_MASK`, `CRT_CTRL_VERTICAL_INTR_EN`, `CRT_DISP_OFFSET(x)`.
- Dependencies/integration: used across the ASPEED driver trio; embeds `drm_simple_display_pipe` and a single connector, indicating a simple KMS topology.
- Risks/study notes: the header mixes SoC-independent structure definitions with raw hardware register encodings. Misspelling `throd_val` mirrors hardware “threshold” naming and appears throughout the implementation.
