# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_universal_plane_regs.h

Source group: `group-001670-2bac7a729310`
Grouped report: `Docs/researches/groups/group-001670-2bac7a729310_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_universal_plane_regs.h`

Purpose: MMIO register and bitfield definitions for SKL-family plane, color, watermark, selective-fetch, and pixel-normalization registers.

Important symbols/configuration:
- Address constructors: `_SKL_PLANE`, `_SKL_PLANE_DW`, `_SEL_FETCH`, and `_MMIO_*` wrappers abstract plane/pipe register spacing.
- Core plane registers: `PLANE_CTL`, `PLANE_STRIDE`, `PLANE_POS`, `PLANE_SIZE`, `PLANE_SURF`, `PLANE_OFFSET`, `PLANE_AUX_DIST`, `PLANE_AUX_OFFSET`, `PLANE_CUS_CTL`, `PLANE_COLOR_CTL`.
- Format/feature bits: `PLANE_CTL_FORMAT_*`, tiling enums, decompression enable bits, alpha/rotation/flip flags, async update bits.
- Color pipeline registers: `PLANE_INPUT_CSC_*`, `PLANE_PRE_CSC_GAMC_*`, `PLANE_POST_CSC_GAMC_*`, `PLANE_CSC_*`.
- Watermark/DDB registers: `PLANE_WM*`, `PLANE_BUF_CFG`, `PLANE_NV12_BUF_CFG`, `PLANE_MIN_BUF_CFG`.
- PSR2 selective fetch and FBC-related normalization: `SEL_FETCH_PLANE_*`, `PLANE_PIXEL_NORMALIZE`.

Dependencies:
- `intel_display_reg_defs.h` macros like `_PIPE`, `_PLANE`, `_PICK`, `REG_FIELD_PREP`, `REG_BIT`.

Integration role:
- Shared hardware contract used by plane programming, watermark programming, and state readout code.
- Encodes generation overlays in bit definitions, e.g. `PLANE_CTL_FORMAT_MASK_SKL` vs `PLANE_CTL_FORMAT_MASK_ICL`, and `PLANE_CTL_TILED_YF == PLANE_CTL_TILED_4`.

Risks:
- Same bit positions are reused with generation-dependent meanings; callers must gate usage carefully by `DISPLAY_VER`.
- Register naming spans pre-ICL, ICL+, TGL+, and Xe3 paths, so wrong helper selection can silently program invalid state.

Study notes:
- Cross-check this header while reading `skl_plane_ctl*()`, `skl_write_plane_wm()`, and `skl_get_initial_plane_config()`; those functions are effectively the executable interpretation of these bitfields.
