# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_scaler.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_scaler.c`
Purpose: programs the UI scaler hardware and its filter coefficients.

- Important symbols: `lan2coefftab16[]` holds 16-tap coefficient presets; `sun8i_ui_scaler_base()` computes scaler block address from mixer generation and channel layout; `sun8i_ui_scaler_coef_index()` maps scale factor to one of the preset tables; `sun8i_ui_scaler_setup()` writes size, step, phase, and horizontal coefficients; `sun8i_ui_scaler_enable()` toggles enable and coeff-ready bits.
- Dependencies: `sun8i_ui_scaler.h`, `sun8i_vi_scaler.h` for DE2/DE3 base constants, regmap writes, `sun8i_layer` config fields.
- Integration role: called by UI layer update code when scaling or subpixel phase handling is required.
- Risks/study notes: only horizontal coefficient RAM is written here; phase/scale inputs are assumed to originate from DRM’s 16.16 fixed-point space and are shifted to 20 fractional bits, so unit mismatches would silently distort output.
