# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_layer.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_layer.c`
Purpose: DRM plane implementation for video-input layers, including RGB/YUV format handling, scaling, coarse downscaling heuristics, CSC triggering, and multi-plane buffer programming.

- Important symbols: `sun8i_vi_layer_update_attributes()` sets format, RGB/YUV mode, alpha for DE3+, and optional FCC global alpha; `sun8i_vi_layer_update_coord()` aligns source rectangles to chroma subsampling, decides scaler use, computes coarse scaling factors (`hn/hm/vn/vm`) from clock-derived capability, and writes DS registers; `sun8i_vi_layer_update_buffer()` programs per-plane pitch and address; `sun8i_vi_layer_atomic_check()` validates formats and scaling bounds.
- Dependencies: DRM atomic helpers, DMA GEM helpers, `sun4i_crtc` to reach mixer clock, CSC helper `sun8i_csc_config()`, VI scaler helper, mixer format conversion.
- Integration role: backs video planes that accept YUV and richer format sets than UI layers; `sun8i_vi_layer_init_one()` also exposes alpha/zpos/color-encoding/range properties.
- Risks/study notes: scaling ability heuristic depends on `clk_get_rate(mixer->mod_clk)` and assumes 80% VI-scaler efficiency; subsampled formats force scaler enable even without resize; only low 32 bits of DMA addresses are written.
