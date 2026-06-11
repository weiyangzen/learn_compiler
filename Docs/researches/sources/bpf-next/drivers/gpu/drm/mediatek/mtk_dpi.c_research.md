# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dpi.c

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dpi.c`
- Purpose: DPI/DP-INTF bridge driver that programs display timings, pixel clocks, output bus format, polarity, YUV/RGB conversion, and optional direct-pin/test-pattern behavior.
- Important symbols/config: `struct mtk_dpi_conf` holds SoC quirks such as pixel-clock factor tables, supported output formats, register masks, `pixels_per_iter`, direct-pin support, and whether the block is clocked by HDMI; bridge atomic check converts negotiated media bus format into `bit_num`, `channel_swap`, `yc_map`, and `color_format`.
- Dependencies/integration: integrates as a DRM bridge plus simple encoder, uses pinctrl states (`sleep`/`default`), clocks (`engine`, `pixel`, `pll`), optional MMSYS format programming, and debugfs for internal test pattern control.
- Risks: manual `refcount`-based power management is easy to misuse; test-pattern debugfs input validation uses unsigned variables with dead `en < 0` / `type < 0` checks; comment says YUV422 matrix choice depends on height, but code tests `mode.hdisplay <= 720`, which looks inconsistent.
- Study notes: `mtk_dpi_set_display_mode()` is the main programming sequence; SoC configs at the bottom explain why the same driver handles classic DPI and newer DP interface blocks.
