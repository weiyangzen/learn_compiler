# Research: sources/bpf-next/drivers/media/common/v4l2-tpg/v4l2-tpg-colors.c

Source group: `group-002103-99d525b1c7d6`
Grouped report: `Docs/researches/groups/group-002103-99d525b1c7d6_research.md`

## `sources/bpf-next/drivers/media/common/v4l2-tpg/v4l2-tpg-colors.c`
- Purpose: defines the V4L2 test-pattern generator’s canonical RGB palette (`tpg_colors`) plus precomputed lookup tables for transfer-function conversion and color-space conversion (`tpg_rec709_to_linear`, `tpg_linear_to_rec709`, `tpg_csc_colors`). The runtime path is table-driven; the `COMPILE_APP` path is an offline generator for regenerating those tables.
- Important symbols/config: `tpg_colors[TPG_COLOR_MAX]` holds base 8-bit sRGB colors, with the first 8 entries specially chosen for CSC testing; generated tables use 12-bit-ish fixed-point values in `0x000..0xff0` to preserve precision. `tpg_csc_colors[V4L2_COLORSPACE_*][V4L2_XFER_FUNC_*][...]` is keyed by kernel enum values, so array dimensions and sparse designated initializers are ABI-sensitive to `videodev2.h`.
- Dependencies: runtime side includes `<linux/videodev2.h>` and `<media/tpg/v4l2-tpg.h>` for enum/layout compatibility. Generator side depends on `libm`, `pow()`, and local conversion matrices/transfer functions such as `rec709_to_bt2020`, `transfer_rgb_to_smpte2084`, and `csc()`.
- Integration role: `v4l2-tpg-core.c` consumes `tpg_colors`, `tpg_rec709_to_linear`, `tpg_linear_to_rec709`, and `tpg_csc_colors` during per-pattern color precalculation, especially for CSC color bars and BT.2020 constant-luminance handling.
- Risks: manual edits to generated tables are fragile; enum growth/reordering in V4L2 headers can silently invalidate sparse table coverage; `csc()` clamps post-matrix RGB into `[0,1]`, so out-of-gamut behavior is intentionally flattened; generator and checked-in tables can drift if not regenerated together.
- Study notes: the interesting logic is in the `COMPILE_APP` section, not the giant static tables. Focus on the matrix set, transfer functions, and the exact generation loop in `main()` to understand what runtime assumptions the fixed tables encode.
