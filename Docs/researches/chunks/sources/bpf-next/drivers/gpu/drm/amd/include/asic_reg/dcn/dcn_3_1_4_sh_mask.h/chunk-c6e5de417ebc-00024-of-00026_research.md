## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.4 register bitfield header. It defines `#define` constants for register field shifts and masks, with no functions, types, control flow, or runtime logic. The visible portion starts mid-definition for `MPCC_OGAM0` and ends mid-definition in the RMU shaper RAMA region table, so it is only a partial view.

Purpose: provide hardware register bit positions for AMD display MPC/MPCC output gamma, gamut remap, output CSC, CRC, pending-status, reset, mux, and RMU shaper blocks. These macros are intended to be paired with register address definitions elsewhere and consumed by low-level register read/modify/write helpers.

Important visible symbol groups:

- `MPCC_OGAM0/1/2/3_*`: output gamma controls for multiple MPCC instances.
  - Control fields include `MPCC_OGAM_MODE`, `MPCC_OGAM_SELECT`, `MPCC_OGAM_PWL_DISABLE`, and corresponding `*_CURRENT` status fields.
  - LUT access fields include `MPCC_OGAM_LUT_INDEX`, `MPCC_OGAM_LUT_DATA`, and `MPCC_OGAM_LUT_CONTROL`.
  - `RAMA` and `RAMB` blocks expose double-buffered gamma curve programming fields per color channel.
  - Region pair macros such as `*_REGION_0_1` through `*_REGION_32_33` pack two regions per register: low region LUT offset at shift `0x0`, low segment count at `0xc`, high region LUT offset at `0x10`, high segment count at `0x1c`.
  - Gamut remap coefficients are packed as two 16-bit fields per register, e.g. `C11_C12_A`, `C13_C14_A`, through `C33_C34_B`.

- `MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`, `MPC_CRC_*`, `MPC_DPP_PENDING_STATUS`, `MPC_PENDING_STATUS_MISC`:
  - Core MPC configuration/status fields.
  - `MPC_SOFT_RESET` exposes reset bits for `MPCC0..3`, `MPC_SFR0..3`, `MPC_SFT0..3`, and whole `MPC_SOFT_RESET`.
  - CRC controls include enable, continuous mode, stereo/interlace mode, source select, pending/update/lock status, and result registers split across AR/GB/C fields.
  - Pending-status masks enumerate DPP surface/config/cursor updates and OPP/MPCC/DWB config updates.

- `ADR_CFG_*_VUPDATE_LOCK_SET{0..3}`, `CFG_VUPDATE_LOCK_SET{0..3}`, `CUR_VUPDATE_LOCK_SET{0..3}`:
  - Per-set vertical-update lock bit definitions, each using bit 0 only.

- `MPC_OUT0..3_*` and `MPC_OUT*_CSC_*`:
  - Output mux, rate-control, flow-control, denorm clamp, and output color-space-conversion fields.
  - `MPC_OUT_CSC_COEF_FORMAT` selects coefficient format per output CSC instance.
  - CSC coefficient registers mirror the gamut-remap packing pattern: two 16-bit coefficients per register, with A/B coefficient banks and `*_MODE_CURRENT` status bits.

- `MPC_RMU_*` and `MPC_RMU0_SHAPER_*`:
  - RMU mux, memory power state, shaper control, offsets/scales, LUT index/data/write-enable, and shaper RAMA region programming fields.
  - `MPC_RMU_MEM_PWR_CTRL` packs power controls for RMU0 and RMU1 into one register.

Dependencies and integration role: this file depends only on the C preprocessor. Its practical dependency is the surrounding AMDGPU/DC register framework that uses `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming conventions to compose hardware register values. It is ABI/binary-tooling relevant because these constants encode the hardware register layout; changing them changes how the driver programs display hardware.

Risks:

- The chunk begins and ends at arbitrary byte boundaries; the first visible line is missing `#define`, and the last line is truncated, so completeness cannot be assessed from this view.
- High-bit masks such as `0x80000000L` and wide masks like `0xFFFF0000L` require care in expression typing and shifting; callers should use the established kernel register helper macros rather than ad hoc signed arithmetic.
- The file is highly repetitive and instance-indexed. Copy/paste or generator errors would be hard to spot manually, especially across `OGAM1/2/3`, `RAMA/RAMB`, and output `0..3` blocks.
- These masks must match silicon documentation exactly. A one-bit drift can corrupt unrelated fields during read/modify/write sequences.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Most packed coefficient registers use low 16 bits for the first value and high 16 bits for the second. Region-pair registers repeat a predictable layout for 34 regions. `*_CURRENT` fields appear to be hardware status/readback companions to programmable mode/select fields.
