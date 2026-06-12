# Chunk Research: chunk_24c00687ef0c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`  
Line range: 2682-5262

## Scope

This chunk is a generated-style AMD DCN 3.0.3 register offset header slice. It contains preprocessor constants only: `mm...` register offset macros and their paired `..._BASE_IDX` segment-selector macros. There are no C functions, structs, enums, storage definitions, executable statements, or inline algorithms in this range.

The range begins mid-pair with `mmCM0_CM_GAMCOR_LUT_CONTROL_BASE_IDX` at line 2682; the matching `mmCM0_CM_GAMCOR_LUT_CONTROL` offset is immediately before the chunk. It then covers the tail of DPP0 color management, DPP0 perfmon, a large DPP1 pipe section, OPP/FMT/DPG/OPPBUF/ODM/OTG display timing blocks for instances 0 and 1, DIO AUX/HPD/global blocks, DIG0 video/audio/DP transmitter blocks, and the beginning of the DIG1 transmitter block. It ends mid-pair at `mmDIG1_AFMT_CNTL` on line 5262; its `_BASE_IDX` companion follows after the requested range.

Within the requested lines there are 2,410 `#define` directives: 1,205 register offset macros and 1,205 `_BASE_IDX` macros. All visible `_BASE_IDX` values are `2`, so this slice maps to the same DCN base segment.

## APIs And Data Surface

The public API surface is the generated macro namespace consumed by AMDGPU display code. Each complete register normally has two macros:

- `mm<REGISTER_NAME>` gives the register offset value.
- `mm<REGISTER_NAME>_BASE_IDX` selects the base segment used by register access helpers.

Important visible macro families include:

- DPP0 color-management tail as `mmCM0_*`: gamma correction RAMA/RAMB programming, blend gamma RAMA/RAMB, degamma RAMA/RAMB, output color-space conversion, shaper control/RAM, memory power, 3D LUT control/index/data/read-write, and test/debug registers.
- DPP0 perfmon as `mmDC_PERFMON7_*`: performance counter control/state/value and high/low count registers.
- DPP1 top/CNVC/DSCL/CM blocks: `mmDPP_TOP1_*`, `mmCNVC_CFG1_*`, `mmCNVC_CUR1_*`, `mmDSCL1_*`, and `mmCM1_*` define conversion, cursor, scaler, line-buffer, color-management, LUT, shaper, memory-power, 3D LUT, and debug offsets for the second DPP instance.
- DPP1 perfmon as `mmDC_PERFMON8_*`, mirroring the DPP0 perfmon layout.
- OPP/output blocks for instances 0 and 1: `mmFMT0/1_*`, `mmDPG0/1_*`, `mmOPPBUF0/1_*`, `mmOPP_PIPE0/1_*`, `mmOPP_PIPE_CRC0/1_*`, `mmDSCRM0/1_*`, and shared `mmOPP_*`, `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_*`, and `mmODM_*` registers.
- OPTC/OTG timing blocks: `mmODM0/1_*` and `mmOTG0/1_*` cover input global control, OTG totals, sync windows, blanking, 3D structure, vertical interrupt positions, global swap locks, stereo control, CRC, test patterns, timing-control registers, memory power, and spare/status registers.
- OPTC perfmon as `mmDC_PERFMON9_*`.
- DIO common, HPD, and AUX blocks: `mmDIO_*`, `mmHPD0/1_*`, and `mmDP_AUX0/1_*` define scratch, interrupt, power-control, hotplug, AUX software/PHY/GTC sync, and wake-control offsets.
- DIG0 path blocks: `mmVPG0_*`, `mmAFMT0_*`, `mmDME0_*`, `mmDIG0_*`, and `mmDP0_*` define generic packet, audio formatter, DME, HDMI/TMDS/DIG frontend, DisplayPort stream/link, secondary packet, MSA, DSC, MSO, and GSP registers.
- DIG1 path beginning: `mmVPG1_*`, `mmAFMT1_*`, `mmDME1_*`, and the start of `mmDIG1_*` through `mmDIG1_AFMT_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative generated data:

1. Address-block comments identify hardware sub-blocks and base addresses.
2. Offset and `_BASE_IDX` macros are emitted as adjacent pairs for each register.
3. Repeated instances are emitted with numbered prefixes, such as `CM0`/`CM1`, `FMT0`/`FMT1`, `OTG0`/`OTG1`, `HPD0`/`HPD1`, `DP_AUX0`/`DP_AUX1`, and `DIG0`/`DIG1`.

Runtime control flow reaches these constants indirectly through DC register accessors, resource table initializers, and block-specific programming routines. Those consumers decide the actual sequencing for scaler setup, LUT programming, timing generation, HPD/AUX transactions, HDMI/DP packet setup, audio setup, performance monitoring, CRC, memory power, and reset behavior.

## State And Data Effects

The chunk defines immutable compile-time constants and has no side effects when included beyond adding preprocessor definitions.

The constants are hardware-state critical indirectly:

- Color-management macros identify indirect LUT and piecewise RAM programming surfaces for gamma correction, blend gamma, degamma, shaper, and 3D LUT state.
- CNVC/DSCL macros identify DPP1 surface format, cursor, scaler, viewport/recout, line-buffer, OBUF, and memory-power registers.
- OPP/FMT/DPG/OPPBUF/OTG/ODM macros identify output pipe formatting, dynamic power gating, buffer control, timing generation, CRC/test pattern, stereo, vblank/vsync, global swap-lock, and memory-power state.
- DIO/HPD/AUX macros identify link-side control and interrupt state for hotplug detection and AUX transactions.
- VPG/AFMT/DME/DIG/DP macros identify stream packet generation, audio formatter state, HDMI metadata/audio/ACR/infoframe controls, TMDS/DIG frontend controls, DP stream/link attributes, MST/DSC/MSO controls, and secondary data packet state.
- Perfmon macros identify counter configuration and counter-value registers, but the events sampled and policy are outside this header.

The `_BASE_IDX 2` invariant matters because generated access helpers normally combine `BASE(mm..._BASE_IDX)` with the offset macro. A wrong base index or missing paired macro can redirect MMIO access even when the offset literal itself is correct.

## Dependencies

- The surrounding file provides the include guard, license header, earlier/later address blocks, and the macro halves split by the chunk boundaries.
- Field-level meanings, bit masks, and shifts are not in this offset header. Consumers need the matching DCN 3.0.3 shift/mask header, typically `dcn_3_0_3_sh_mask.h`, or equivalent generated field metadata.
- Address computation depends on AMDGPU/DC register helper macros and base-segment definitions outside this chunk. These helpers are responsible for translating `_BASE_IDX 2` plus the offset literal into an MMIO address.
- Functional consumers live in AMD display driver code for DPP, color, scaler, OPP/OTG, DIO/AUX/HPD, stream encoder, AFMT/VPG, DP link, perfmon, CRC, power, and reset programming.
- The values are generated from an ASIC register database. Local manual edits must stay synchronized with the hardware spec and sibling generated headers.

## Risks And Invariants

- The chunk boundaries split register macro pairs. Line 2682 is only the `_BASE_IDX` for `mmCM0_CM_GAMCOR_LUT_CONTROL`, while line 5262 is only the offset for `mmDIG1_AFMT_CNTL`.
- Offset/base-index pairs are the unit of correctness. A missing pair member can break register-list macros at compile time; a wrong value can compile while targeting the wrong hardware register.
- All visible base-index macros are `2`. Any exception introduced in this range would be suspicious and should be checked against generated-source data.
- Repeated instance families are easy to mis-edit. `CM0` and `CM1`, `OTG0` and `OTG1`, `AFMT0` and `AFMT1`, `VPG0` and `VPG1`, and `DP_AUX0` and `DP_AUX1` look parallel but map to different hardware instances and offsets.
- Apparent gaps in offset values are hardware-defined. For example, address blocks change base address, and some register offsets jump within a block; consumers should not synthesize missing offsets by arithmetic.
- LUT/index/data register groups are stateful indirect programming surfaces. This header provides addresses only; required lock/update, index, data-write, and double-buffer sequencing is external.
- Names such as `*_MEM_PWR`, `*_SOFT_RESET`, `*_INTERRUPT_*`, `*_CRC_*`, and `*_STATUS` imply access semantics that this file does not encode. Read-only, write-one-to-clear, polling, or trigger behavior must come from masks/specs and consuming code.
- Similar DCN 3.0.x offset headers may share many macro names, but this file is DCN 3.0.3-specific. Values should not be assumed interchangeable with `dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, or `dcn_3_0_2_offset.h`.

## Unresolved Cross-Chunk References

- The complete `dce_dc_dpp0_dispdec_cm_dispdec` block starts before line 2682. This chunk omits earlier `CM0` controls such as post-CSC, gamut-remap, bias, and the offset macro for `mmCM0_CM_GAMCOR_LUT_CONTROL`.
- The following chunk is needed for `mmDIG1_AFMT_CNTL_BASE_IDX` and the rest of `dce_dc_dio_dig1_dispdec`, including later TMDS/DIG control registers after `AFMT_CNTL`.
- Include guard, generation provenance, and any top-of-file metadata are outside this range.
- Field masks and shifts for every register in this chunk are outside this file slice.
- Runtime users that build register tables or program hardware sequencing are outside this chunk; this report cannot confirm access ordering or field semantics from offsets alone.
