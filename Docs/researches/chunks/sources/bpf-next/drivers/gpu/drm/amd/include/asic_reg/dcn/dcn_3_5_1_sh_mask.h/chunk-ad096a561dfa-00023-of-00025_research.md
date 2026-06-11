## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register bitfield mask/shift header. It exposes C preprocessor constants for MPCC MCM color-management blocks, mainly `MPCC_MCM1`, `MPCC_MCM2`, and part of `MPCC_MCM3`. The constants encode register field positions (`__SHIFT`) and bit masks (`_MASK`) used by DRM AMD display code to pack/unpack hardware register values.

Important visible groups:
- `MPCC_MCM*_MPCC_MCM_SHAPER_*`: shaper LUT control, offsets/scales, LUT index/data, write enable, and RAM A/B region programming.
- `MPCC_MCM*_MPCC_MCM_3DLUT_*`: 3D LUT mode, size, index/data, 30-bit data mode, read/write control, output normalization, and RGB output offset/scale fields.
- `MPCC_MCM*_MPCC_MCM_1DLUT_*`: 1D LUT control, LUT index/data/control, RAM A/B start/end/slope/base/offset, and region segment tables.
- `MPCC_MCM*_MPCC_MCM_MEM_PWR_CTRL`: memory power control/status fields for shaper, 3DLUT, and 1DLUT memories.

The repeated `REGION_N_N+1` definitions show a consistent packed layout: lower region LUT offset at shift `0x0`, lower region segment count at `0xc`, upper region LUT offset at `0x10`, upper region segment count at `0x1c`, with masks like `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`. Start/end control fields similarly repeat per RGB channel and RAM bank, e.g. start values use `0x0003FFFFL` plus start segment mask `0x07F00000L`; end controls often split low 16-bit endpoint and upper base/slope fields.

Dependencies are implicit preprocessor use only: this header defines no functions, types, includes, or executable logic in the visible chunk. Its integration role is as a hardware ABI map between driver code and DCN register layouts; callers depend on exact mask/shift values matching the ASIC register specification.

Risks:
- Any incorrect constant silently corrupts hardware register programming.
- The chunk begins and ends mid-file; the first visible line appears to be missing `#define`, and the final `MPCC_MCM3...` definition is truncated, so this view is incomplete.
- Heavy repetition makes copy/paste or generator errors hard to spot manually.
- `L`-suffixed masks rely on C integer widths; usage should preserve unsigned/register-width handling elsewhere.

Study notes:
- Treat symbol names as structured metadata: instance (`MPCC_MCM1/2/3`), register, field, and whether it is a shift or mask.
- Compare repeated blocks by instance to detect deltas; in this chunk, `MPCC_MCM1` and `MPCC_MCM2` layouts appear largely mirrored, with `MPCC_MCM3` continuing the same pattern until truncation.
- This file is likely consumed through AMD register helper macros that combine `*_SHIFT` and `*_MASK`; understanding those helpers is necessary before judging runtime behavior.
