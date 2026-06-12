# Chunk Research: chunk_0537af5eb169_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 22637-25152

## Scope

This chunk is a data-only slice of the generated DCN 3.1.5 shift/mask header. It defines C preprocessor constants for register bitfield shifts and masks used by AMD display code when programming MPC/MPCC color blocks, RMU shaper and 3D LUT blocks, and ABM backlight/luma/histogram blocks.

The range contains no functions, structs, enums, inline helpers, or executable statements. It contains 2,105 `#define` lines: 1,052 `__SHIFT` definitions and 1,053 `_MASK` definitions. The one-mask surplus is caused by chunk boundaries: the slice begins with two trailing masks for `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7` whose shift definitions are above the requested range, and it ends before the final `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS__ABM1_BL_REG_READ_MISSED_FRAME_CLEAR_MASK` line.

Visible address-block comments divide the chunk into:

- The tail of `dce_dc_mpc_mpcc_ogam2_dispdec`, covering OGAM2 RAMB region masks and gamut-remap fields.
- All visible `dce_dc_mpc_mpcc_ogam3_dispdec`, covering MPCC OGAM3 control, LUT programming, RAMA/RAMB piecewise-linear regions, and gamut-remap matrix fields.
- `dce_dc_mpc_mpc_ocsc_dispdec`, covering MPC output muxing, denorm/clamp controls, output CSC coefficient formats, and output CSC matrices for outputs 0-3.
- `dce_dc_mpc_mpc_rmu_dispdec`, covering RMU control, memory power state, RMU0/RMU1 shaper LUTs, shaper RAMA/RAMB region descriptors, and RMU0/RMU1 3D LUT controls.
- The start of `dce_dc_opp_abm0_dispdec` and `dce_dc_opp_abm1_dispdec`, covering ABM0 fully through `ABM0_DC_ABM1_BL_MASTER_LOCK`, then ABM1 through most of `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS`.

## APIs And Data Defined

The public API surface is the generated macro namespace consumed by AMD DC register-table macros. Each field is represented by a pair shaped like:

- `<REGISTER>__<FIELD>__SHIFT`, holding the bit offset.
- `<REGISTER>__<FIELD>_MASK`, holding the field mask as a `...L` integer literal.

Important macro families in this chunk include:

- `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_*`: continuing OGAM2 RAMB region descriptors for regions 6-33. Each region pair packs two LUT offsets and two segment-count fields with offsets at bits 0/16 and segment counts at bits 12/28.
- `MPCC_OGAM2_MPCC_GAMUT_REMAP_*` and `MPCC_OGAM2_MPC_GAMUT_REMAP_C*_*`: OGAM2 gamut-remap mode, coefficient format, and A/B matrix coefficient fields. Coefficients are 16-bit fields packed two per register.
- `MPCC_OGAM3_MPCC_OGAM_*`: OGAM3 output gamma mode/select/current-status fields, LUT index/data/control fields, per-channel RAMA/RAMB start/end/offset fields, and repeated RAMA/RAMB region descriptors for regions 0-33.
- `MPCC_OGAM3_MPCC_GAMUT_REMAP_*` and `MPCC_OGAM3_MPC_GAMUT_REMAP_C*_*`: OGAM3 gamut-remap control and A/B coefficient matrix fields, mirroring the OGAM2 pattern.
- `MPC_OUT[0-3]_*`: four MPC output instances, each with mux/rate/flow-control fields, denorm min/max clamp fields for R/Cr, G/Y, and B/Cb, CSC mode fields, and A/B output CSC coefficient matrix fields.
- `MPC_OUT_CSC_COEF_FORMAT`: per-output coefficient-format selectors for output CSC blocks 0-3 and current readback fields.
- `MPC_OCSC_TEST_DEBUG_INDEX` and `MPC_OCSC_TEST_DEBUG_DATA`: debug index/data access fields for output CSC testing.
- `MPC_RMU_CONTROL` and `MPC_RMU_MEM_PWR_CTRL`: RMU0/RMU1 mux selection/status and memory power force/disable/state/low-power mode fields.
- `MPC_RMU[0-1]_SHAPER_*`: shaper LUT mode/current-status, offsets, scales, LUT index/data/write-enable, and RAMA/RAMB piecewise-linear region descriptors.
- `MPC_RMU[0-1]_3DLUT_*`: 3D LUT mode, size/current-status, index, 16-bit pair data, 30-bit data, read/write control, output normalization factor, and per-channel output offset/scale fields.
- `ABM0_*` and `ABM1_*`: backlight PWM levels and control, grouped register locks, ABM enable/bypass, input CSC coefficient selectors, ACE offset/slope/threshold fields, HGLS read-progress fields, histogram and luma-statistics fields for ABM0, and the beginning of the equivalent ABM1 block.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through token-pasting register access helpers:

1. A DCN 3.1.5 implementation includes `dcn_3_1_5_offset.h` and this matching `dcn_3_1_5_sh_mask.h`.
2. Register-list macros such as `SF(...)` or `ABM_SF(...)` paste register and field tokens into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
3. The generated shift/mask values are stored in register field tables.
4. Runtime helpers such as register update/get/wait macros use those tables to compose MMIO read-modify-write values.

Because of that pattern, this header does not branch or call anything, but an incorrect bit position or mask changes runtime hardware programming for color transforms, LUT selection, RMU power state, ABM frame-locking, histogram reads, or backlight calculations.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe mutable hardware state controlled elsewhere.

State described by this chunk includes:

- MPCC output gamma state: active/current OGAM modes, LUT indices/data, LUT host/config selections, per-channel RAMA/RAMB PWL endpoints, offsets, and region segmentation.
- Gamut-remap state: coefficient format, active/current remap mode, and A/B 3x4 matrix coefficient banks for OGAM2/OGAM3.
- MPC output state: output mux selection, flow/rate-control error/ack/disable bits, denorm mode and clamp ranges, output CSC coefficient format, output CSC modes, and A/B CSC matrix banks for four outputs.
- RMU state: RMU muxing, memory power state, low-power mode, shaper offsets/scales/LUT RAMs, PWL region descriptors, and 3D LUT index/data/read-write controls.
- ABM state: PWM ambient/user/target/current/final/minimum levels, ABM enable flags, frame-start update locks, HGLS and ACE locks, luma statistics, histogram bin shift metadata, histogram result registers, and master-lock state.

Several fields are status or readback fields rather than simple controls, such as `*_MODE_CURRENT`, `*_MUX_STATUS`, `*_MEM_PWR_STATE`, `*_REG_UPDATE_PENDING`, `*_READ_IN_PROGRESS`, `*_MISSED_FRAME`, and histogram/luma result fields.

## Dependencies

- Direct include users for this ASIC header include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, and DCN 3.1.5 GPIO factory/translate files.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`; this chunk only gives bit layout, not MMIO register offsets.
- MPC field-table consumers are visible in headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h`, where `SF(MPC_OUT0_CSC_MODE, MPC_OCSC_MODE, mask_sh)` and RMU `SF(...)` entries paste these generated names.
- RMU runtime users are visible in `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.c`, where register helpers read or update `MPC_RMU_CONTROL` and `MPC_RMU_MEM_PWR_CTRL` fields.
- ABM field-table consumers are visible in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h`, where `ABM_SF(...)` entries paste ABM register and field names into mask/shift table entries.
- Correct operation also depends on the broader AMD DC register-helper macros that interpret the generated tables, such as `REG_UPDATE`, `REG_GET`, `REG_WAIT`, and related MMIO helpers.

## Risks And Invariants

- Exact generated-name fidelity is the primary invariant. These macros are API tokens for preprocessor concatenation; renaming a register, field, suffix, or instance number can break builds even if the numeric value remains valid.
- Shift and mask pairs must stay consistent. A mask with a mismatched shift can silently write adjacent hardware fields.
- Repeated instance families must remain aligned. `MPC_OUT0` through `MPC_OUT3`, `MPC_RMU0`/`MPC_RMU1`, and ABM0/ABM1 blocks intentionally repeat near-identical layouts; copy/paste drift between instances would compile but program the wrong bits.
- Banked A/B coefficient registers are distinct state. Confusing `_A` and `_B` gamut/CSC matrix fields can update the inactive or wrong coefficient bank.
- Many fields are lock/update/readback controls around frame timing, including `*_REG_LOCK`, `*_UPDATE_AT_FRAME_START`, `*_UPDATE_PENDING`, `*_READBACK_DB_REG_VALUE_EN`, and `*_IGNORE_MASTER_LOCK_EN`. Incorrect masks can cause missed-frame status, stale reads, or updates outside the intended frame boundary.
- Power-state fields in `MPC_RMU_MEM_PWR_CTRL` are especially sensitive because runtime code waits on memory power-state readbacks after forcing/clearing power controls.
- Full-width masks such as histogram result masks (`0xFFFFFFFFL`) are intentional result-register fields, not missing subfield decomposition.
- Chunk-local pair validation must account for boundaries: the chunk begins after part of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7` and ends before the last mask for `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS`.

## Unresolved Cross-Chunk References

- Lines before 22637 contain the first part of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7` and all earlier OGAM2 control, RAMA, and RAMB fields. Those are needed to validate the full OGAM2 block.
- Line 25153, just outside the requested range, contains the final `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS__ABM1_BL_REG_READ_MISSED_FRAME_CLEAR_MASK`; following lines contain `ABM1_DC_ABM1_HG_MISC_CTRL` and the rest of ABM1's luma/histogram block.
- The matching register offsets and base-index information are outside this chunk in `dcn_3_1_5_offset.h`.
- The generated source database for these ASIC register definitions is not present in the chunk, so hardware-authoritative meanings for enum values, legal ranges, and side effects must be resolved externally.
- Runtime sequencing for programming OGAM LUTs, gamut remap, OCSC, RMU shaper/3D LUT, and ABM is implemented in other display modules; this chunk only exposes the bitfield contract those modules consume.
