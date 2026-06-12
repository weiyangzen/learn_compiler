# Chunk Research: chunk_2272e8b046f7_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Line range: 7655-10196

## Scope and Role

This chunk is a generated-style AMD DCN 3.2.1 register offset header segment. It contains only C preprocessor constants: register-address macros and paired `_BASE_IDX` macros, all with base index value `2`.

The visible range starts in the middle of the `dce_dc_opp_fmt2_dispdec` block, beginning at `regFMT2_FMT_CLAMP_COMPONENT_B_BASE_IDX`, then covers OPP pipe 2/3 tail blocks, DSCRM, OPP top, ODM/OTG 0-3, OPTC misc, HPD 0-4, DP/DIG 0-3, the full DP4 block, and the start of DIG4. It ends at `regDIG4_HDMI_ACR_48_0`, so the DIG4 HDMI/audio/TMDS register set continues in the next chunk.

This file does not implement executable logic. Its role is to provide stable symbolic MMIO offsets used by AMDGPU display code and register tables for DCN 3.2.1 hardware programming.

## Visible API Surface

- The chunk exposes 2,394 macros: 1,197 register offset macros and 1,197 matching `_BASE_IDX` macros.
- The first partial group is `FMT2`, with the tail of formatter pipe 2 controls: dynamic expansion, formatter control, bit-depth control, dither seeds, clamp control, side-by-side stereo, 4:2:0 map memory, and 4:2:2 control. The block header and first formatter component registers begin before this chunk.
- OPP pipe 2 and 3 groups cover:
  - `OPPBUF2` and `OPPBUF3` buffer controls and 3D parameters.
  - `OPP_PIPE2` and `OPP_PIPE3` pipe-control registers.
  - `OPP_PIPE_CRC2` and `OPP_PIPE_CRC3` CRC control, mask, and result registers.
  - `DPG3` display pattern generator control, ramp, dimensions, color, offset, and status.
  - `FMT3` formatter clamp, dynamic expansion, control, bit depth, dither, stereo, 4:2:0, and 4:2:2 registers.
- `DSCRM0` through `DSCRM3` expose `DSCRM_DSC_FORWARD_CONFIG` offsets for DSC forward routing.
- `OPP_TOP` exposes top-level OPP clock and ABM control offsets.
- `ODM0` through `ODM3` expose identical OPTC input blocks: global control, data source select, data format, bytes per pixel, width, input clock, memory config, and spare register.
- `OTG0` through `OTG3` each expose 104 register offsets for timing generator programming. The repeated set includes horizontal/vertical totals and blank/sync controls, trigger and force-count controls, flow/interlace/stereo controls, pixel readback, status counters, count reset, vertical interrupt positions, CRC windows/results, static screen and 3D structure controls, global sync lock controls, update locks, global controls, DRR controls, DTO constants, request control, DSC start position, pipe update status, and spare register.
- `OPTC_MISC` exposes global sync lock source selection and OPTC miscellaneous spare registers.
- `HPD0` through `HPD4` expose hot-plug detect interrupt status/control, RX interrupt timer, filter control, and toggle filter control.
- `DP0` through `DP4` each expose 83 DisplayPort register offsets. The repeated set includes link control, pixel format, MSA colorimetry/misc/timing, video stream timing and M/N values, link framing, HBR2 patterns, PHY controls/training/symbols/8b10b/PRBS/scrambling, CRC controls/results, fast training, secondary data packets, audio M/N readback, MSE/SAT MST controls and status, DPIA spare, MSO, DSC, double-buffering, metadata transmission, ALPM, GSP8-GSP11, GSP enable double-buffer status, and AUX-less ALPM controls.
- `DIG0` through `DIG3` each expose 53 digital encoder/HDMI/TMDS register offsets. The repeated set includes front-end control, output CRC, clock/test/random patterns, FIFO controls, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet/GC/double-buffer/ACR status registers, AFMT, backend enable/control, TMDS controls/patterns/DC balancing, DIG version, and force-disable.
- `DIG4` begins at line 10128 and is partial in this chunk. Visible offsets cover `DIG_FE_CNTL` through `HDMI_ACR_48_0`; the remaining DIG4 HDMI ACR, AFMT, backend, TMDS, version, and force-disable offsets continue after line 10196.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register access tables or MMIO read/write expressions.

The implied use pattern is:

1. Select a register macro such as `regOTG0_OTG_CONTROL`, `regDP3_DP_DSC_CNTL`, or `regDIG1_HDMI_CONTROL`.
2. Pair it with its `_BASE_IDX` macro when the AMDGPU register helper expects an address-space/base-index selector.
3. Use a companion shift/mask header to compose or decode field values for the selected register.
4. Read, write, or update the hardware register through AMDGPU display register helper code outside this file.

The only sequencing semantics visible here are encoded by register families and names. For example, OTG timing totals, update locks, vertical interrupts, CRC controls, and DRR controls are related hardware state; DP link, PHY training, secondary packet, DSC, MST, and ALPM registers are related DisplayPort link state; DIG HDMI packet, audio clock regeneration, AFMT, backend, and TMDS registers are related encoder state.

## State Model

- All state represented here is hardware MMIO state, not C storage. The macros define register addresses, not register contents.
- Every visible register offset has a paired `_BASE_IDX` macro with value `2`; consumers rely on this pairing when constructing register lists.
- Repeated display instances are represented by suffixed macro prefixes:
  - OPP/FMT/OPPBUF/CRC instance 2 is partially visible and instance 3 is complete.
  - ODM and OTG instances 0-3 are complete.
  - HPD instances 0-4 are complete in this chunk.
  - DP instances 0-4 are complete in this chunk.
  - DIG instances 0-3 are complete; DIG4 is partial.
- Address-block comments encode generated grouping and base-address metadata. Visible bases include OPP pipe base addresses `0x2d0` and `0x438`, ODM bases `0x0` through `0xc0`, OTG bases `0x0` through `0x600`, HPD bases `0x0` through `0x80`, and DIO DP/DIG bases `0x0` through `0x1000`.
- Register offsets generally increase within each block, but not every address in the range is represented. Gaps are part of the hardware register map and must not be compacted by consumers.

## Dependencies and Integration Points

- This header depends on the broader AMDGPU/DC register access framework that knows how to combine `reg...` offsets and `_BASE_IDX` constants into MMIO addresses.
- Companion DCN 3.2.1 shift/mask headers define the bitfields for the registers named here. This chunk only supplies offsets.
- OPP/FMT/OPPBUF/DPG/DSCRM macros integrate with output-pixel processing, formatter setup, test pattern generation, CRC capture, DSC routing, and ABM/OPP clock control code.
- ODM and OTG macros integrate with stream timing, output timing generation, dynamic refresh rate, update-lock, global sync lock, vertical interrupt, CRC, DSC start-position, and pipe update-status code.
- HPD macros integrate with hot-plug interrupt, debounce/filter, and RX interrupt handling.
- DP macros integrate with DisplayPort link training, PHY programming, MST/MSE, secondary data packets, audio timing, DSC, MSO, metadata, ALPM, GSP, and AUX-less ALPM support.
- DIG macros integrate with digital encoder setup for HDMI/TMDS paths, HDMI packet generation, audio clock regeneration, AFMT, output CRC, backend enablement, and forced disable paths.

## Risks and Invariants

- Register offsets are hardware-contract values. A wrong offset or wrong `_BASE_IDX` can direct MMIO to the wrong register, causing display bring-up failures, link training errors, corrupted timing, missed interrupts, or writes to unrelated hardware state.
- The chunk begins and ends inside register families. Automated research or regeneration must merge with neighboring chunks before treating `FMT2` or `DIG4` as complete families.
- Repeated instance groups must remain structurally aligned. DP0-DP4, DIG0-DIG4, OTG0-OTG3, ODM0-ODM3, and HPD0-HPD4 differ primarily by prefix and offset ranges; a missing or shifted register in one instance can break array/table initialization in consumer code.
- `_BASE_IDX` naming is part of the generated API. Tools must preserve the one-to-one relationship between `regFOO_BAR` and `regFOO_BAR_BASE_IDX`.
- Gaps in offsets are intentional. Consumers or analysis tools should not assume dense register numbering.
- Similar names across DP, DIG, OTG, and OPP domains make copy/paste mistakes hard to catch by inspection. The prefix is semantically significant: for example, `regDP4_DP_DSC_CNTL` and `regDIG4_*` belong to different DIO sub-blocks even though they share base address `0x1000`.

## Unresolved Cross-Chunk References

- Lines before 7655 contain the start of `dce_dc_opp_fmt2_dispdec`, including the block comment and earlier `FMT2` component clamp definitions. This chunk only sees the tail of that block.
- OPP/FMT/DPG instances before pipe 2, plus any earlier OPP top or related common definitions, are outside this chunk.
- The companion shift/mask definitions for all visible registers are outside this file range.
- The source code that consumes these offsets for display programming, interrupt handling, link training, timing generation, DSC, MST, ALPM, HDMI audio/packet setup, and hot-plug handling is outside this chunk.
- The `DIG4` block continues after line 10196 with the rest of HDMI ACR/status, AFMT, backend, TMDS, DIG version, and force-disable offsets.
