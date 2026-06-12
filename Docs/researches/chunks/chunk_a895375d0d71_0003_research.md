# Chunk Research: chunk_a895375d0d71_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`  
Line range: 5161-7654

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 register-offset header. It contains C preprocessor constants for AMD display-core MMIO register offsets and their paired `*_BASE_IDX` segment selectors.

The range is data-only header content. It has no functions, structs, enums, inline helpers, includes, conditionals, or executable statements. It starts inside the `dce_dc_mpc_mpcc_ogam1_dispdec` block at `regMPCC_OGAM1_MPCC_OGAM_CONTROL_BASE_IDX`, covers MPCC output gamma, MPCC multi-color-management, MPC output CSC, ABM/backlight, and early OPP blocks, and ends inside the `dce_dc_opp_fmt2_dispdec` block at `regFMT2_FMT_CLAMP_COMPONENT_B`.

Visible address-block coverage includes:

- Tail of MPCC OGAM instance 1: `regMPCC_OGAM1_MPCC_OGAM_CONTROL_BASE_IDX` through `regMPCC_OGAM1_MPC_GAMUT_REMAP_C33_C34_B_BASE_IDX`.
- Complete MPCC OGAM instances 2 and 3, with base comments `0x2f0` and `0x468`.
- Complete MPCC MCM instances 0-3, with base comments `0x0`, `0x240`, `0x480`, and `0x6c0`.
- Complete MPC output CSC block `dce_dc_mpc_mpc_ocsc_dispdec`.
- Complete ABM instances 0-3, with base comments `0x0`, `0x104`, `0x208`, and `0x30c`.
- Complete DPG/FMT/OPPBUF/OPP_PIPE/OPP_PIPE_CRC blocks for OPP instances 0 and 1 where present.
- Complete `dce_dc_opp_dpg2_dispdec` and the first three visible `regFMT2_*` offset macros from `dce_dc_opp_fmt2_dispdec`.

## APIs And Data Defined

- The API surface in this line range is 2,402 `#define` lines: 1,201 register-offset macros and 1,201 `*_BASE_IDX` macros. Most offset macros have their matching base-index macro adjacent in this chunk, but the first and last logical pairs are split by chunk boundaries.
- Register macros use the generated `reg<block><instance>_<REGISTER>` naming convention. Examples include `regMPCC_OGAM2_MPCC_OGAM_LUT_INDEX 0x0165`, `regMPCC_MCM0_MPCC_MCM_3DLUT_DATA 0x048c`, `regMPC_OUT0_CSC_MODE 0x03f1`, `regABM0_BL1_PWM_USER_LEVEL 0x0e7b`, and `regFMT2_FMT_CLAMP_COMPONENT_B 0x18f2`.
- MPCC/MPC/ABM macros in this range use `*_BASE_IDX` value `3`. OPP-side DPG, FMT, OPPBUF, OPP pipe, and OPP pipe CRC macros use `*_BASE_IDX` value `2`.
- The OGAM families define output-gamma programming offsets for MPCC instances 1-3: OGAM control, LUT index/data/control, RAM A/B piecewise-linear start/end/offset/region registers for B/G/R channels, gamut-remap coefficient format/mode, and matrix coefficient pairs for coefficient banks A and B.
- The MCM families define multi-color-management offsets for MPCC instances 0-3: shaper control, shaper offset/scale, shaper LUT index/data/write-enable mask, shaper RAM A/B regions, 3D LUT mode/index/data/read-write controls, 3D LUT output normalization/offset, 1D LUT control/index/data/control, 1D LUT RAM A/B curve regions, and `MPCC_MCM_MEM_PWR_CTRL`.
- The MPC OCSC block defines output multiplexer and denormalization offsets for outputs 0-3, plus output CSC coefficient format and per-output CSC mode/matrix coefficient banks A and B.
- The ABM families define backlight and adaptive backlight management offsets for ABM instances 0-3: PWM ambient/user/target/current/final/minimum duty-cycle controls, ABM control, update sample rate, register lock, IPCSC coefficient selection, ACE slopes/threshold/misc control, luma statistics, histogram/gain sample-rate and bin-shift controls, 24 histogram result registers, and `BL_MASTER_LOCK`.
- The OPP-side DPG blocks define display pattern-generator control, ramp control, dimensions, RGB/YCbCr colour registers, offset segment, and status for instances 0-2.
- The OPP-side FMT blocks define formatter clamp components, dynamic expansion control, formatter control, bit-depth/dither seed controls, clamp control, side-by-side stereo control, 4:2:0 memory control, and 4:2:2 control for instances 0-1. Instance 2 is only partially visible in this chunk.
- The OPPBUF, OPP pipe, and OPP pipe CRC blocks define output-buffer controls/3D parameters/control1, pipe control, CRC control/mask, and CRC result registers for instances 0-1.

## Control Flow

There is no runtime control flow in this chunk. The only structure is generated declaration order: address-block comments identify a hardware block and base address, followed by alternating register-offset and `*_BASE_IDX` macros.

The typical consuming flow is indirect:

1. DCN 3.2.1 display code includes `dcn_3_2_1_offset.h` and the matching `dcn_3_2_1_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX` tokens.
3. Helper macros such as `BASE(...)`, `SR(...)`, `SRI(...)`, or `REG(...)` combine the generated offset with the selected register segment/base index.
4. The resolved address is stored in block register tables or passed to AMD display MMIO read/write/update helpers.

This chunk therefore affects behavior only through compile-time address data. Wrong values would not alter C control flow, but they would make later display code access the wrong hardware register.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to derive absolute MMIO addresses for DCN 3.2.1 display blocks.
- MPCC OGAM and MCM consumers use these offsets to program output gamma, shaper LUTs, 1D LUTs, 3D LUTs, gamut remap matrices, per-channel curve regions, and MCM memory-power control.
- MPC OCSC consumers use these offsets to select MPC output sources, configure denormalization clamps, and program output color-space-conversion matrices for outputs 0-3.
- ABM consumers use these offsets to observe luma/histogram state and program adaptive backlight/PWM behavior, including current/target levels, sample rates, ACE controls, histogram bin shifts, and master locking.
- OPP consumers use these offsets to configure test pattern generation, formatter clamp/bit-depth/dither/stereo/420/422 behavior, output buffers, pipe controls, and OPP pipe CRC capture/readback.
- Repeated instance prefixes are semantically significant. For example, `regABM2_DC_ABM1_HG_RESULT_10` and `regABM3_DC_ABM1_HG_RESULT_10` describe the same logical register in different ABM instances, not aliases.
- The paired `*_BASE_IDX` values are part of the address contract. Consumers rely on the exact pasted macro names as well as the numeric offset values.

## Dependencies

- Direct include consumers include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`, which includes both `dcn/dcn_3_2_1_offset.h` and `dcn/dcn_3_2_1_sh_mask.h`.
- DCN 3.2.1 resource construction uses the generated offset constants while creating display resources such as MPC, OPP, timing, link, AUX/I2C, hubbub, and related block objects.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`; this chunk supplies offsets and base indexes only, not bit shifts, masks, or field encodings.
- Enum/value semantics for visible MPCC OGAM and MPCC MCM fields are external to this header. Related enum names are visible in generated SoC enum headers, but this offset chunk does not define those encodings.
- Absolute address construction depends on the AMD display register helper layer and generated base-address data, including token-pasting helpers that expect `reg...` and `reg..._BASE_IDX` names to exist exactly.
- Neighbor DCN offset headers for other ASIC revisions are similar but separate hardware contracts. Similar names in `dcn_3_2_0_offset.h` or other DCN revisions cannot be substituted without validating the target ASIC map.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. A single changed offset or base index can silently retarget MMIO for color-management, ABM, or OPP programming.
- Offset and base-index macros must stay paired and named consistently. Token-pasting consumers can fail to build if one side is missing, or worse, access the wrong register if a pasted name resolves to an unintended macro.
- The range starts after `regMPCC_OGAM1_MPCC_OGAM_CONTROL` and includes only its `*_BASE_IDX`; reviewing this chunk alone can make that first pair look malformed.
- The range ends at `regFMT2_FMT_CLAMP_COMPONENT_B` without its `*_BASE_IDX`, so the final FMT2 register pair is incomplete in this slice.
- Repeated instance groups are highly regular but not interchangeable. Copy/paste or regeneration errors in instance digits, base comments, or offset strides would compile cleanly while targeting the wrong MPCC, ABM, DPG, FMT, OPPBUF, or CRC instance.
- Numeric gaps are normal in generated hardware maps. For example, FMT blocks skip some offsets before `FMT_422_CONTROL`; missing numeric values do not by themselves imply missing macros.
- Base-index value changes are as risky as offset changes. The same offset interpreted through segment `2` versus segment `3` would address a different register space.
- Macro spelling is an API. Names such as `DC_ABM1_*` appearing under `regABM0_*` through `regABM3_*` are generated hardware names and should not be normalized by hand.
- Manual edits should preserve ordering and formatting enough for downstream scripts, diff reviews, and generated-register audits to compare this file with hardware source data.

## Unresolved Cross-Chunk References

- Lines before 5161 contain the include guard, earlier DCN 3.2.1 register blocks, the full `dce_dc_mpc_mpcc_ogam0_dispdec` block, the `dce_dc_mpc_mpcc_ogam1_dispdec` address-block comment, and `regMPCC_OGAM1_MPCC_OGAM_CONTROL`.
- Lines after 7654 contain `regFMT2_FMT_CLAMP_COMPONENT_B_BASE_IDX`, the rest of `dce_dc_opp_fmt2_dispdec`, later OPP/OPTC/DIO-related blocks, and the closing part of the generated header.
- Field-level semantics for every visible register require `dcn_3_2_1_sh_mask.h` and any generated enum headers that define field values.
- The code paths that decide when and how to program these registers are outside this chunk, mainly in DCN 3.2.1 resource construction and shared AMD display block implementations for MPC, OPP, ABM, formatter, CRC, and color-management programming.
- The source generator or hardware register database is not visible here, so the authoritative reason for offsets, block ordering, instance strides, and reserved gaps remains external.
