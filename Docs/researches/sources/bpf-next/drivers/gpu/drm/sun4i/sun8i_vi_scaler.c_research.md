# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_scaler.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_scaler.c`
Purpose: VI scaler programming, including large coefficient tables for luma/chroma filters and format-aware phase handling.

- Important symbols: multiple static coefficient tables (`lan3coefftab32_*`, `lan2coefftab32`, `bicubic*`) for RGB vs subsampled YUV cases; `sun8i_vi_scaler_base()` selects DE2/DE3/DE33 register region; `sun8i_vi_scaler_set_coeff()` writes luma/chroma horizontal and vertical coefficient RAM; `sun8i_vi_scaler_setup()` writes size, step, phase, chroma input geometry, optional DE3 scale mode, and programs coefficients.
- Dependencies: `sun8i_vi_scaler.h`, regmap, DRM format metadata (`hsub`, `vsub`), mixer generation info in `layer->cfg`.
- Integration role: shared scaler backend for VI layers and DE33 UI layers.
- Risks/study notes: comment notes BSP-derived chroma phase math for 4:2:0 with no deeper rationale; coefficient selection currently uses `hstep` for both horizontal and vertical table index selection, which is visible behavior to inspect when reviewing vertical-quality assumptions.
