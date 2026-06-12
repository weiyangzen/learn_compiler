# Chunk Research: chunk_ef2393e703f4_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 5277-7889

## Scope

This chunk is a generated register-offset header slice for AMD DCN 3.5 display hardware. It contains only C preprocessor constants: each hardware register appears as a `#define reg... <offset>` plus a matching `#define reg..._BASE_IDX <segment-index>`. There are no functions, structs, enums, or executable statements in this range.

The requested range starts inside the `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec` address block. The block header is just before the chunk at lines 5261-5262, and its first registers are also in the previous chunk. This chunk ends inside `dce_dc_dio_dp_aux4_dispdec`; the rest of that AUX4 block continues after line 7889.

## Macro API Surface

The public API exposed by this chunk is the macro namespace used by DC/DMUB register-list code:

- `reg<REGISTER_NAME>` gives the register's per-segment offset.
- `reg<REGISTER_NAME>_BASE_IDX` gives the index into the DCN register-base table.
- Consumer code combines the two with macros such as `BASE(reg##reg_name##_BASE_IDX) + reg##reg_name`.

Visible consumer pattern:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c` includes `dcn/dcn_3_5_0_offset.h` and defines `REG_OFFSET_EXP(reg_name)` as `BASE(reg##reg_name##_BASE_IDX) + reg##reg_name`.
- Resource and hardware block initialization code elsewhere in `drivers/gpu/drm/amd/display` uses the same token-pasting convention to populate register offset tables.
- Field masks and shifts are not in this file; consumers pair these offsets with `dcn_3_5_0_sh_mask.h`.

## Address Blocks Covered

Main block families in this chunk:

- Lines 5277-5324: tail of `CNVC_CFG2`, with floating-point blue scale, color keying, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha registers for DPP2.
- Lines 5327-5654: DPP2 cursor, scaler, color-management, and DPP perfmon registers. This includes `CNVC_CUR2`, `DSCL2`, `CM2`, and `DC_PERFMON13`.
- Lines 5657-6066: DPP3 top, converter config, cursor, scaler, color-management, and DPP perfmon registers. This mirrors the DPP2 coverage with `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, `CM3`, and `DC_PERFMON14`.
- Lines 6069-6447: OPP instances 0-3 plus OPP top, DSC remap/forwarding, pipe CRC, buffer, DPG, formatter, and `DC_PERFMON16`.
- Lines 6450-7503: OPTC/OTG/ODM timing-generator area for ODM0-3, OTG0-3, OPTC miscellaneous, and `DC_PERFMON17`.
- Lines 7506-7705: DIO shared I2C, DIO miscellaneous/link control, HPD0-4 hotplug-detect blocks, and `DC_PERFMON18`.
- Lines 7708-7889: DP AUX0-4 register blocks. AUX0-3 are complete in this chunk; AUX4 is partial and stops at `regDP_AUX4_AUX_LS_STATUS_BASE_IDX`.

All macros in this slice use `_BASE_IDX 2`, indicating they resolve through the same DCN display-register base segment table entry, even though address-block comments list different local base addresses.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time expansion:

1. A DCN 3.5 consumer includes this offset header.
2. The consumer invokes a register-list macro containing logical register names.
3. Token-pasting constructs `reg...` and `reg..._BASE_IDX` names.
4. The consumer adds the offset to `ctx->dcn_reg_offsets[base_idx]` or an equivalent base table entry.
5. Later register read/write helpers use the resolved numeric MMIO address.

Because there is no C logic here, behavior depends entirely on consistency between these offset macros, the matching field-mask header, and the consumer register lists.

## State Represented

The file itself is stateless. The constants map mutable hardware state in these blocks:

- DPP2/DPP3 plane-processing state: format conversion, color keying, cursor colors, scaler coefficients, line-buffer power, gamut remap, gamma/degamma, and debug data.
- OPP state: output formatter clamp/dither/randomization, dynamic pixel generation, OPP buffer control, OPP pipe control, and pipe CRC capture/result registers.
- OPTC state: ODM input selection and OTG timing, blanking, sync, vertical update, vready, CRC, stereo, test pattern, double-buffer, global swap lock, and trigger registers.
- DIO state: DC I2C transaction/status registers, DIO link control/status, hotplug-detect interrupt/filter/timer registers, and DP AUX software/link-service/DPHY/GTC-sync state.
- Perfmon state: DC performance counter controls, counter values, and status for DPP2, DPP3, OPP, OPTC, and DIO domains.

## Dependencies

Direct dependencies are implicit through naming conventions rather than C declarations:

- The base index value depends on the platform-populated DCN register-base array, e.g. `ctx->dcn_reg_offsets[2]` in DMUB/DC consumers.
- Field-level access requires matching `reg...__FIELD` masks and shifts from `dcn_3_5_0_sh_mask.h`.
- Register-list macros in DC/DMUB source must name registers exactly as this header defines them. A typo or missing generated macro becomes a compile-time failure.
- Runtime correctness depends on the ASIC's actual DCN 3.5 register map matching these generated offsets.

## Risks

- The chunk boundaries are not semantic. The first visible line is a continuation of `CNVC_CFG2`, and the last visible block `DP_AUX4` is incomplete.
- The repeated instance families are easy to miscompare by eye. DPP2/DPP3, OPP0-3, OTG0-3, HPD0-4, and DP_AUX0-4 differ mainly by instance number and offset progression.
- Every register needs both the offset macro and `_BASE_IDX` macro. Missing one side breaks token-pasted consumers.
- Address gaps are present and likely correspond to reserved or absent registers; consumers must not assume dense offset ranges from this header.
- The address-block `base address` comments are documentation only. The compiled offsets come from the macro values plus `BASE_IDX`.
- Hand edits would be high risk because this file is generated and must stay synchronized with field masks, register-list macros, and hardware specifications.

## Unresolved Cross-Chunk References

- Previous chunk: owns the start of `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`, including its address-block comment and the first `CNVC_CFG2` registers before `regCNVC_CFG2_FCNV_FP_SCALE_B`.
- Next chunk: owns the remainder of `dce_dc_dio_dp_aux4_dispdec`, including AUX4 DPHY, GTC-sync, and wake-control registers visible after line 7889.
- Other generated headers: field definitions for the registers in this chunk are in `dcn_3_5_0_sh_mask.h`, not in this offset header.
- Consumer code: the actual register access behavior is determined by DC/DMUB register tables and helpers outside this chunk, especially code that expands `reg...` and `reg..._BASE_IDX` into absolute MMIO addresses.
