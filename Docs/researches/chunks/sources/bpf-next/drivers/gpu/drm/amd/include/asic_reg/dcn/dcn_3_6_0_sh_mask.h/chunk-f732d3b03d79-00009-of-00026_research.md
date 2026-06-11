## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMDGPU DCN 3.6 register field header. It defines bit shifts and masks for display color-management hardware blocks, using the naming pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

The visible code is purely preprocessor constants; there are no functions, structs, includes, or runtime logic in this chunk.

Important symbol groups:

- `MPCC_OGAM2_*`: tail end of output gamma/gamut-remap definitions for MPCC OGAM2, including RAMB region descriptors and gamut remap coefficient registers.
- `MPCC_OGAM3_*`: full visible block for MPCC OGAM3 output gamma:
  - `MPCC_OGAM_CONTROL`, LUT index/data/control.
  - RAMA/RAMB start, slope, base, end, offset, and region tables.
  - Gamut remap mode, coefficient format, and A/B coefficient banks.
- `MPCC_MCM0_*`: multi-color-management block 0:
  - Shaper LUT control, offsets/scales, LUT index/data/write enable.
  - Shaper RAMA/RAMB region programming.
  - 3D LUT mode, index, data, 30-bit data path, read/write control, output normalization and offsets.
  - 1D LUT control, LUT access, RAMA/RAMB programming.
  - `MPCC_MCM0_MPCC_MCM_MEM_PWR_CTRL` memory power control/state fields.
- `MPCC_MCM1_*`: beginning and most of multi-color-management block 1, mirroring MCM0 with equivalent shaper, 3D LUT, and 1D LUT field definitions.

Dependencies and integration role:

- These constants encode hardware register ABI details for AMD display programming.
- Driver code elsewhere likely combines these masks/shifts with register read-modify-write helpers to program gamma LUTs, shaper LUTs, 3D LUTs, gamut remap matrices, and memory power states.
- The repeated `RAMA`/`RAMB` banks suggest double-buffered LUT memory programming, with current/select fields used to switch active banks.

Risks:

- The chunk starts and ends mid-definition, so this excerpt is not independently compilable.
- A single wrong mask or shift would silently program the wrong hardware bits.
- The heavy repetition across OGAM/MCM instances makes copy-generation errors hard to spot manually.
- Several fields share common packed layouts, for example region LUT offset at bits `0:8`, segment count at `12:14`, paired second region at `16:24` and `28:30`; callers must preserve reserved gaps.
- `L`-suffixed constants are used throughout; consumers should apply them in unsigned-width register contexts carefully.

Study notes:

- Treat this file as a register map, not as algorithmic code.
- Learn the recurring field layouts first: LUT index/data, RAMA/RAMB region pairs, per-channel R/G/B start/end/offset values, A/B coefficient banks.
- For debugging color pipeline bugs, map high-level operations to these groups: shaper LUT, 3D LUT, 1D LUT/OGAM, gamut remap, then memory power control.
