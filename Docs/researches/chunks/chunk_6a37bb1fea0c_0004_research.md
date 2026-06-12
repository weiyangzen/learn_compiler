# Chunk Research: chunk_6a37bb1fea0c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 7583-10143

## Scope

This chunk is a declarative slice of AMD DCN 4.1.0 register-offset definitions. It contains preprocessor constants only: `reg...` register offset macros plus matching `reg..._BASE_IDX` macros. There are no functions, structs, enums, or executable statements in this range.

The line window starts in the middle of the `MPCC_MCM3` address block and ends in the middle of the `DP2` address block. Inside the complete portion of the chunk, address-block comments divide the register map into MPC output color-space conversion, OPP/ABM/output-pipe blocks, OPTC/ODM/OTG timing blocks, and DIO DP/DIG encoder blocks.

## APIs And Register Surface

The API exposed by this chunk is the macro namespace consumed by the AMD display driver register-access tables. Each logical register appears as an offset macro and almost always a paired `_BASE_IDX` macro. The offset value is the register address relative to the generated address-space model, while `_BASE_IDX` selects the register base segment used by AMD's generated register helpers.

Major register families visible in this chunk:

- `regMPCC_MCM3_*` at lines 7583-7603 completes the visible tail of MCM3 second gamut-remap, memory power, and 3D LUT fast-load registers. The first visible line is only a `_BASE_IDX` for a register whose offset definition is in the previous chunk.
- `regMPC_OUT*` and `regMPC_OCSC_*` at lines 7606-7748 cover MPC output muxing, denorm controls, clamp values, per-output CSC modes and coefficient banks A/B for outputs 0-3, plus OCSC test debug index/data.
- `regABM0_*` through `regABM3_*` at lines 7751-8075 expose four adaptive backlight management blocks. Each ABM instance includes PWM user/ambient/target/current/final/minimum levels, update sample rate, locks, ACE controls, histogram/luma statistics, bin shift flags/indexes, result index/data, and backlight master lock.
- `regDPG*`, `regFMT*`, `regOPPBUF*`, `regOPP_PIPE*`, and `regOPP_PIPE_CRC*` at lines 8079-8399 define four OPP instances. These cover display pattern generator controls/status, formatter clamp/dither/bit-depth/420/422 controls, OPP buffer controls, pipe control, and pipe CRC control/masks/results.
- `regDSCRM*` and OPP top-level registers at lines 8407-8435 provide DSC forward configuration per instance plus global `OPP_MEM_PWR_CTRL`, `OPP_DEBUG_CONTROL`, and `OPP_ABM_CONTROL`.
- `regODM0_*` through `regODM3_*` at lines 8439-8523 expose four ODM input blocks with global control, CRTC/OPP IDs, memory power control/status, debug controls, and spare registers.
- `regOTG0_*` through `regOTG3_*` at lines 8527-9475 expose four timing-generator instances. Each instance includes horizontal/vertical timing, blanking, sync, trigger, force-count, flow/stereo/interlace/status, snapshots, interrupts, update locks, CRC windows and readbacks, static screen, 3D, global sync, manual controls, DRR controls, M constants, request/update/pstate/spare registers.
- `regGSL_*`, `regOPTC_*`, and `regODM_MEM_*` at lines 9479-9495 provide OPTC miscellaneous/global sync and ODM memory power controls/status.
- `regDP0_*` and `regDP1_*` at lines 9499-10001 define complete DisplayPort encoder blocks for instances 0 and 1. The visible surface includes link control, pixel format, MSA colorimetry/misc/timing, video timing and M/N, link framing, DPHY training/symbol/CRC/fast-training, TU and secondary-data controls, audio M/N, MSE/MSO controls/status, ALPM, GSP, symbol counters, panel replay, and double-buffer controls.
- `regDIG0_*` and `regDIG1_*` at lines 9691-10120 define digital front/back-end and HDMI/TMDS-related encoder controls for instances 0 and 1, including FE/BE enable/clock/control, output CRC, test/random patterns, FIFO control, HDMI metadata/audio/ACR/VBI/infoframe/generic packets, HDCP I2C controls, TMDS controls, AFMT, and DIG version.
- `regDP2_*` begins at lines 10123-10143 with the start of DisplayPort encoder instance 2. Only the first ten non-`_BASE_IDX` DP2 registers are in this chunk, ending at `regDP2_DP_VID_N`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

- Address-block comments identify the hardware block and declared base address.
- Register macros are grouped by hardware instance and then by register order within that block.
- Every normal offset macro is followed by a `_BASE_IDX` macro, which external AMD register-access code uses with generated register lists and field/mask headers.

External driver code supplies the actual control flow by including this header, choosing register macros for a hardware generation, and performing MMIO reads/writes through AMD display register helper macros.

## State

The chunk encodes static hardware-address metadata rather than mutable software state. The important state dimensions are:

- Register identity: macro names such as `regOTG2_OTG_MASTER_EN` or `regDP1_DP_SEC_CNTL7`.
- Register offset: hexadecimal constants such as `0x1c5d` for `regOTG2_OTG_MASTER_EN` or `0x2292` for `regDP1_DP_SEC_CNTL7`.
- Register base index: paired constants, usually `2` for OPP/OPTC/DIO blocks in this chunk and `3` for MPC/ABM-related blocks. These base indexes are part of the generated AMD register-addressing contract.
- Hardware instance replication: several blocks repeat with regular instance strides. Examples include ABM bases `0x0`, `0x104`, `0x208`, `0x30c`; OPP pipe bases `0x0`, `0x168`, `0x2d0`, `0x438`; ODM bases `0x0`, `0x40`, `0x80`, `0xc0`; OTG bases `0x0`, `0x200`, `0x400`, `0x600`; and DIO DP/DIG bases `0x0`, `0x490`, `0x920`.
- Incomplete boundary state: line 7583 is a base-index macro whose matching offset macro is before this chunk, and line 10143 is an offset macro whose matching base-index macro is after this chunk.

## Dependencies

This header slice depends on the rest of the AMD DCN generated register-header set:

- Field and mask definitions in adjacent generated headers for DCN 4.1.0. This file supplies offsets only; bit layouts are not present here.
- AMD display-core register tables that reference these macro names to build per-generation `reg_offsets`, `shift`, and `mask` tables.
- MMIO read/write helper macros in the AMD DRM display driver that combine `reg...` offsets with `_BASE_IDX` values.
- The hardware register map for DCN 4.1.0 display controller blocks, including MPC, MPCC/MCM, OPP, OPTC/OTG/ODM, DIO DP, DIG, HDMI, TMDS, HDCP, and ABM units.
- The surrounding portions of `dcn_4_1_0_offset.h`, because this chunk starts and ends inside generated hardware-block groups.

## Risks

- Macro names and values are part of the build-time contract for AMD display code. Renaming or removing a macro can break compilation in register-table initializers even though this file has no executable logic.
- Wrong offsets or `_BASE_IDX` values can cause driver reads/writes to target the wrong MMIO register. The risk is high for repeated instance blocks because many names differ only by an instance number while offsets follow similar but not always visually obvious strides.
- The chunk includes timing-generator control registers such as update locks, master enable, global sync, interrupts, DRR, and pstate controls. Bad mappings in these macros could affect modeset timing, vblank/interrupt behavior, variable refresh, or display synchronization.
- DP/DIG/HDMI/TMDS register definitions cover link training, stream metadata, audio packetization, HDCP I2C controls, ALPM, GSP, symbol counters, and panel replay. Misaddressing these registers can cause link bring-up, audio, content protection, or low-power display regressions.
- The generated pattern is easy to damage mechanically. A missing `_BASE_IDX`, swapped instance prefix, or copied offset from a sibling instance might not be caught by C syntax checks.
- Because the chunk begins and ends mid-block, local-only review cannot prove completeness for `MPCC_MCM3` or `DP2`; the adjacent chunks must be checked before making claims about those full blocks.

## Unresolved Cross-Chunk References

- The matching offset definition for `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_C31_C32_A_BASE_IDX` is outside this chunk, immediately before line 7583. The full `MPCC_MCM3` MCM/3D LUT/gamut-remap block requires the previous chunk.
- Earlier `MPCC_MCM3` register families, including the start of first and second gamut-remap coefficient groups, are outside this range. This chunk only contains the tail of that block.
- `regDP2_DP_VID_N` at line 10143 is missing its paired `_BASE_IDX` within this chunk; the definition continues at line 10144 and beyond. The complete `DP2` block, and likely subsequent DIO instances, require the next chunk.
- Bit-field meanings, access types, reset values, and programming sequences are not visible in this offset-only header. They must be researched in companion mask/shift headers, AMD display register programming code, or hardware documentation.
- No include sites are visible in this chunk. The exact consumers that instantiate these macros into `dcn_4_1_0` register tables must be resolved elsewhere in the AMD display driver tree.
