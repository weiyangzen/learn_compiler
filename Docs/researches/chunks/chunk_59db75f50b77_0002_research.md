# Chunk Research: chunk_59db75f50b77_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`  
Line range: 2615-5119

## Scope Summary

This chunk is a generated AMD DCN 4.1.0 register-offset header slice. It contains preprocessor constants only: every visible hardware register is exposed as a `reg...` macro with a numeric register index, paired with a `reg..._BASE_IDX` companion macro. There are no functions, structs, enums, executable branches, or local includes in this line range.

The range starts at the tail of `dcn_dcec_dcbubp1_dispdec_hubpret_dispdec`, continues through complete HUBP/HUBPREQ/HUBPRET/CURSOR register groups for DCBUBP instances 2 and 3, then covers DPP pipe instances 0 through 3 from CNVC/CM cursor/scaler/color-management/DPP-top blocks. The chunk ends inside the `dcn_dcec_dpp3_dispdec_cm_dispdec` color-management block at `regCM3_CM_GAMCOR_LUT_INDEX`.

There are 1198 non-`_BASE_IDX` register constants visible in this slice. All visible `_BASE_IDX` companion values are `2`, so this range belongs to the display register base segment selected by `BASE(2)` in consumers.

## APIs and Entry Points

The API exposed by this chunk is a flat macro namespace for register table construction and MMIO access:

- Offset macros use the form `reg<block><instance>_<register>` and expand to hexadecimal register indices, for example `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regCURSOR0_3_DMDATA_CNTL`, `regDSCL2_SCL_MODE`, and `regCM3_CM_GAMCOR_LUT_INDEX`.
- Base-index macros use the exact same name plus `_BASE_IDX`, for example `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS_BASE_IDX`. Consumers combine `BASE(reg..._BASE_IDX) + reg...`.
- Address-block comments preserve generated hardware grouping and per-instance base addresses. DCBUBP1 uses base `0x370`, DCBUBP2 uses `0x6e0`, DCBUBP3 uses `0xa50`, and DPP instances use bases `0x0`, `0x5ac`, `0xb58`, and `0x1104`.

Visible address-block coverage:

| Lines | Register count | Address block | Base |
| --- | ---: | --- | --- |
| 2615-2622 | 4 | tail of `dcn_dcec_dcbubp1_dispdec_hubpret_dispdec` | `0x370` |
| 2625-2669 | 21 | `dcn_dcec_dcbubp1_dispdec_cursor0_dispdec` | `0x370` |
| 2670-2733 | 30 | `dcn_dcec_dcbubp2_dispdec_hubp_dispdec` | `0x6e0` |
| 2734-2893 | 78 | `dcn_dcec_dcbubp2_dispdec_hubpreq_dispdec` | `0x6e0` |
| 2894-2917 | 10 | `dcn_dcec_dcbubp2_dispdec_hubpret_dispdec` | `0x6e0` |
| 2918-2963 | 21 | `dcn_dcec_dcbubp2_dispdec_cursor0_dispdec` | `0x6e0` |
| 2964-3027 | 30 | `dcn_dcec_dcbubp3_dispdec_hubp_dispdec` | `0xa50` |
| 3028-3187 | 78 | `dcn_dcec_dcbubp3_dispdec_hubpreq_dispdec` | `0xa50` |
| 3188-3211 | 10 | `dcn_dcec_dcbubp3_dispdec_hubpret_dispdec` | `0xa50` |
| 3212-3257 | 21 | `dcn_dcec_dcbubp3_dispdec_cursor0_dispdec` | `0xa50` |
| 3258-3323 | 31 | `dcn_dcec_dpp0_dispdec_cnvc_cfg_dispdec` | `0x0` |
| 3324-3363 | 18 | `dcn_dcec_dpp0_dispdec_cm_cur_dispdec` | `0x0` |
| 3364-3553 | 93 | `dcn_dcec_dpp0_dispdec_dscl_dispdec` | `0x0` |
| 3554-3751 | 97 | `dcn_dcec_dpp0_dispdec_cm_dispdec` | `0x0` |
| 3752-3766 | 6 | `dcn_dcec_dpp0_dispdec_dpp_top_dispdec` | `0x0` |
| 3767-3832 | 31 | `dcn_dcec_dpp1_dispdec_cnvc_cfg_dispdec` | `0x5ac` |
| 3833-3872 | 18 | `dcn_dcec_dpp1_dispdec_cm_cur_dispdec` | `0x5ac` |
| 3873-4062 | 93 | `dcn_dcec_dpp1_dispdec_dscl_dispdec` | `0x5ac` |
| 4063-4260 | 97 | `dcn_dcec_dpp1_dispdec_cm_dispdec` | `0x5ac` |
| 4261-4276 | 6 | `dcn_dcec_dpp1_dispdec_dpp_top_dispdec` | `0x5ac` |
| 4277-4342 | 31 | `dcn_dcec_dpp2_dispdec_cnvc_cfg_dispdec` | `0xb58` |
| 4343-4382 | 18 | `dcn_dcec_dpp2_dispdec_cm_cur_dispdec` | `0xb58` |
| 4383-4572 | 93 | `dcn_dcec_dpp2_dispdec_dscl_dispdec` | `0xb58` |
| 4573-4770 | 97 | `dcn_dcec_dpp2_dispdec_cm_dispdec` | `0xb58` |
| 4771-4785 | 6 | `dcn_dcec_dpp2_dispdec_dpp_top_dispdec` | `0xb58` |
| 4786-4851 | 31 | `dcn_dcec_dpp3_dispdec_cnvc_cfg_dispdec` | `0x1104` |
| 4852-4891 | 18 | `dcn_dcec_dpp3_dispdec_cm_cur_dispdec` | `0x1104` |
| 4892-5081 | 93 | `dcn_dcec_dpp3_dispdec_dscl_dispdec` | `0x1104` |
| 5082-5119 | 18 | start of `dcn_dcec_dpp3_dispdec_cm_dispdec` | `0x1104` |

## Control Flow

There is no runtime control flow in this header slice. The effective flow is compile-time macro expansion:

1. A DCN 4.1.0 consumer includes `dcn_4_1_0_offset.h`, usually with `dcn_4_1_0_sh_mask.h`.
2. Resource or service macros concatenate register names using helpers such as `SRI_ARR(...)`, `SRI(...)`, or `REG_OFFSET_EXP(...)`.
3. The macro expansion resolves each register to `BASE(reg..._BASE_IDX) + reg...`, with `BASE(2)` used by all visible entries in this chunk.
4. Runtime code reads or writes the resulting offsets through AMDGPU display register helpers.

Direct visible consumers include `dmub/src/dmub_dcn401.c` and `dc/irq/dcn401/irq_service_dcn401.c`, both of which include this offset header and the matching mask/shift header. The broader DCN 4.0.1 resource path also constructs HUBP and DPP register arrays in `dc/resource/dcn401/dcn401_resource.h`, using the same macro families defined here.

## State and Data Structures

This chunk defines immutable constants, not in-memory state. The hardware state addressed by the constants includes:

- HUBPRET read-line state for instance 1: read-line value/status and interrupt registers.
- Cursor fetch and metadata state for instances 1, 2, and 3: cursor control, surface address low/high, size, position, hot spot, stereo control, destination offset, cursor memory power status/control, DMDATA address/control/QoS/status/software data, and HUBP 3D LUT address/control/DLG parameters.
- HUBP2/HUBP3 surface viewport state: surface/address/tiling config, primary/secondary viewport starts and dimensions for luma and chroma, MCACHE split coordinate, request size, hubp control, clock control, VM page config, MALL config/status, MCACHE ID config, debug buses, and measurement windows.
- HUBPREQ2/HUBPREQ3 fetch/request state: pitch, VMID, primary/secondary luma/chroma addresses, flip controls, surface in-use and earliest-in-use addresses, DCN expansion, TTU/QoS registers for surfaces and cursors, VM aperture/TLB settings, blank/destination/scaler timing, prefetch/vblank/flip/nominal parameters, per-line delivery, cursor settings, ref-to-pixel frequency conversion, memory power, UCLK p-state force, and status registers.
- CNVC_CFG0-3 converter state: surface pixel format, format control, floating-point bias/scale per color channel, color-keyer controls and color channels, alpha LUT, pre-dealpha, pre-CSC matrix/bias coefficients, coefficient format, pre-degamma, and pre-realpha.
- CM_CUR0-3 cursor color-management state: cursor color controls, FP scale/bias, and A/B matrix mode plus matrix coefficients.
- DSCL0-3 scaler state: coefficient RAM tap selection/data, scaler mode/tap control, 2-tap/manual replicate controls, luma/chroma horizontal and vertical scale ratios and initial phases, overscan/blanking/recout/MPC geometry, line-buffer format/memory, DSCL and OBUF memory power, EASF/scaler-control matrix settings, EASF ring estimation and bilateral-filter PWL segments, and ISHARP controls/PWL segments.
- CM0-2 complete color-management state in this chunk: post-CSC controls/matrices/bias, CM bias, gamma-correction LUT index/data/control, RAM A/B PWL start/end/region/offset controls, random seeds, memory power, test debug, dealpha, HDR multiplier, gamut-remap matrix, clamp/range/denorm controls, MPC alpha, shaper and 3D LUT controls/data/offsets, and final test debug.
- CM3 partial state: control, post-CSC matrix/bias, CM bias, gamma-correction control, and LUT index through line 5119.
- DPP_TOP0-2 top-level state: DPP control, required opportunistic clock, clock control, debug, debug bus, and host read.

## Dependencies

The chunk depends on the outer include guard and file-level license/header context defined outside the requested range. It does not include headers or declare dependencies directly.

Practical consumers depend on these definitions in several ways:

- `dmub_dcn401.c` uses `REG_OFFSET_EXP(reg_name)` as `BASE(reg##reg_name##_BASE_IDX) + reg##reg_name`, so every listed DMUB register must have both offset and base-index macros.
- `irq_service_dcn401.c` similarly computes IRQ register offsets with `SRI(...)`/`SRI_DMUB(...)`, depending on the same naming convention and base-index pairing.
- `dcn401_resource.h` uses `SRI_ARR(name, block, id)` to build runtime register arrays for HUBP and DPP instances. Many names in this chunk are referenced there, including `HUBPREQ`, `HUBP`, `HUBPRET`, `CURSOR0_`, `CNVC_CFG`, `CM_CUR`, `DSCL`, `CM`, and `DPP_TOP`.
- Field-level masks and shifts are not in this file. Consumers pair these offsets with `dcn_4_1_0_sh_mask.h` and with higher-level DC display register structures.
- The numeric base indices rely on the local definition of `DCN_BASE__INST0_SEG2` and `BASE_INNER/BASE` helpers in consumers; this chunk only supplies the selector value `2`.

## Risks and Edge Cases

- This is generated hardware data. A one-digit offset or `_BASE_IDX` error can compile cleanly while causing runtime register access to hit the wrong display block.
- The range begins mid-address-block. Lines 2601-2614 contain the start of `HUBPRET1`, but this chunk only sees `HUBPRET1_HUBPRET_READ_LINE1` through `HUBPRET1_HUBPRET_READ_LINE_STATUS`.
- The range ends mid-address-block. `CM3` continues after line 5119 with `CM_GAMCOR_LUT_DATA`, `CM_GAMCOR_LUT_CONTROL`, RAM A/B PWL controls, memory-power/test-debug, shaper, 3D LUT, and related color-management offsets.
- The same logical register families repeat across instances, but the offsets are not simply interchangeable. DPP instance base spacing and DCBUBP instance base spacing differ, and cross-version DCN headers may define the same names at different offsets.
- Numeric gaps appear inside blocks, for example around HUBPREQ VM/TLB and surface-flip ranges. Code must not infer contiguous register ranges from surrounding macros.
- All visible base indices are `2`, while earlier file sections can use other base indices. Mixing symbols from the wrong generated header or wrong ASIC family may still compile if names match but will target the wrong MMIO address.
- `DPP_REG_LIST_DCN401_COMMON_RI` in `dcn401_resource.h` references full CM register families. Because this chunk only contains the beginning of `CM3`, full validation of DPP3 color-management coverage requires later chunks.

## Unresolved Cross-Chunk References

- Previous chunk content is needed for the complete `HUBPRET1` block before line 2615, and likely for earlier HUBP/HUBPREQ/CURSOR instance 0/1 definitions used by the same `HUBP_REG_LIST_DCN401_RI(id)` macro.
- Later chunk content is needed for the rest of `CM3` after line 5119 and for subsequent DPP3/DPP4+ or other display blocks in the same oversized header.
- Field masks, shifts, and bit semantics for every register named here live in the matching `dcn_4_1_0_sh_mask.h` or related generated headers, not in this offset slice.
- The exact set of initialized instances and how many DPP/HUBP pipes are exposed on a given ASIC is determined by DCN 4.0.1 resource creation code outside this chunk.
- Register generation provenance is not visible here. Any intentional reserved gaps, renamed registers, or DCN 4.1.0-specific differences from earlier DCN versions must be resolved against adjacent chunks or the generator source.
