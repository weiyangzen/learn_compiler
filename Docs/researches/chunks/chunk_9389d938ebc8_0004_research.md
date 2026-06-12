# Chunk Research: chunk_9389d938ebc8_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 8104-10761

## Scope

This chunk is a middle section of the generated AMD DCN 4.2.0 register offset header. It contains only C preprocessor constants: 1,185 register-address macros and 1,185 matching `*_BASE_IDX` macros. There are no functions, structs, enums, inline helpers, storage definitions, or executable statements.

The range starts inside the `dce_dc_dpp3_dispdec_cm_dispdec` address block at the tail of CM3 gamma-correction register definitions and ends immediately after the first `regDIG1_DIG_FE_CNTL` macro in the `dce_dc_dio_dig1_dispdec` block. Every visible macro in this chunk uses base index `2`, indicating the same generated register aperture/index class for these display blocks.

## APIs And Register Families

- CM3 color-management tail: gamma-correction RAM A/B region registers, per-channel start/end/offset controls, HDR multiplier, memory power controls/status, dealpha/coef-format controls, test debug index/data, and histogram configuration, index/data, status, lock, and interrupt control.
- DC performance monitors: `DC_PERFMON13` for DPP3, `DC_PERFMON14` for OPP, `DC_PERFMON15` for OPTC, and `DC_PERFMON16` for DIO. Each family exposes counter control, counter state, perfmon control, current-value/interrupt-misc, high, and low value registers.
- DCOH AUX/HPD and muxing: DP AUX0-AUX4 software/arb/interrupt/status/data/PHY wake registers; HPD0-HPD4 interrupt/status/control/fast-training/toggle-filter registers; DPIA mux0-mux5 control; PHY mux0-mux4 control and port type; and top-level DCOH clock/status/spare registers.
- OPP output-pixel-processing blocks for pipes 0-3: FMT clamp, dynamic expansion, bit-depth, control, dither, debug, memory power, test debug, forced-data, and 4:2:2 control registers; DPG control/VRES/offset/dim/status registers; OPPBUF control registers; OPP pipe control; OPP pipe CRC control/result registers; shared OPP top clock/spare registers; and DSCRM0-DSCRM3 DSC forward config.
- OPTC/ODM/OTG timing blocks: ODM0-ODM3 input global/source control, memory power, and spare registers; OTG0-OTG3 timing generator totals, blanking, sync, control, stereo, vertical interrupt, CRC, test/debug, vertical count, static screen, triple-buffer, global swap lock, lock/status, underflow/watchdog, and spare registers; OPTC misc GSL source select and data-format control; and ODM memory power controls.
- DIO and stream mapping: DIO I2C setup/speed/transaction/data/interrupt/arbitration/debug/memory power registers, scratch registers, clock control, DFT controls, FEC control, stream encoder clock enable, debug select, transmitter control, and DIO status; DIG stream-to-link mapper controls for DIG0-DIG4.
- DIG0/VPG0/APG0/DME0 and DP0: VPG0 generic packet/GSP/ISRC/status/memory power registers; APG0 control/debug/audio CRC/ramp/status/DTO/memory/spare registers; DME0 control and memory control; DIG0 front-end, HDMI metadata/audio/infoframe/generic-packet/CRC/test/debug/memory/version registers; and DP0 link/DPHY/training/payload/audio/secondary-data/MST/MSE/MSA/MSO/ALPM/symbol-count/panel-replay registers.
- DIG1 beginning: VPG1, APG1, and DME1 mirror the DIG0-adjacent VPG/APG/DME register families. The chunk ends at `regDIG1_DIG_FE_CNTL`, so the rest of DIG1 front-end/HDMI registers are outside this range.

## Control Flow

There is no runtime control flow. The header contributes compile-time integer constants used by downstream AMDGPU display code when calculating MMIO register addresses. Runtime sequencing, polling, locking, read-modify-write behavior, and interrupt handling are all supplied by consumers outside this file.

The only visible structure is generated ordering: each address block comment names a hardware block and base address, followed by `reg...` offset macros and matching `reg..._BASE_IDX` macros. Repeated instance families generally appear in monotonically increasing instance order, such as AUX0-AUX4, HPD0-HPD4, FMT/DPG/OPPBUF/OPP_PIPE/CRC for OPP pipes 0-3, ODM0-ODM3, OTG0-OTG3, and DIG0 then DIG1.

## State And Data Effects

The macros directly mutate no software state, allocate no memory, and perform no I/O. They describe hardware state reachable through AMD display MMIO:

- CM3 state covers gamma LUT segmentation, HDR/color-processing coefficients, memory power, debug, and histogram capture/reporting.
- AUX and HPD state covers DisplayPort sideband transactions, AUX arbitration and low-speed data paths, PHY wake, hotplug detection, interrupt control, and filter timing.
- Mux state controls routing between DPIA/PHY resources and display outputs.
- OPP/FMT/DPG/CRC state covers output formatting, clamping, dithering, dynamic expansion, display pattern generation, output buffering, pipe control, CRC generation, memory power, and DSC forwarding.
- OPTC/OTG/ODM state covers timing generator dimensions and syncs, vertical interrupts, CRCs, static-screen detection, stream locks, global swap lock, underflow/watchdog status, ODM input routing, and memory power.
- DIO/DIG/DP/VPG/APG/DME state covers I2C/DDC, stream encoder mapping, HDMI packetization and audio, DisplayPort link training and MST/MSE payload scheduling, secondary data packets, ALPM/panel replay support, video/audio packet generation, metadata engine controls, and debug/status paths.
- Perfmon state exposes hardware counters and sampled values for DPP, OPP, OPTC, and DIO blocks.

Incorrect constants here would silently redirect reads or writes to the wrong display register. Because the file is generated and macro-only, the compiler cannot validate hardware meaning beyond normal macro substitution.

## Dependencies

- This file depends on the include guard and generated-header context defined outside this chunk. The file header identifies it as `dcn_4_2_0_offset.h` with SPDX MIT licensing and AMD copyright.
- Consumers depend on the naming contract `reg<block>_<register>` for register offsets and `reg<block>_<register>_BASE_IDX` for selecting the base-address table used by AMDGPU register access helpers.
- Field masks and shifts are not defined in this offset header. Callers must combine these offsets with companion `dcn_4_2_0_sh_mask.h` definitions, generated register lists, and block-specific register-access macros.
- Runtime semantics depend on AMD DCN display subsystems outside this file: color-management programming, link encoder/AUX/HPD handling, output formatting, timing generator setup, DisplayPort/HDMI stream setup, audio packet generation, and perfmon collection.
- The repeated instance layout depends on cross-chunk definitions before and after this range. For example, CM3 begins before line 8104, and DIG1 continues after line 10761.

## Risks And Invariants

- The chunk starts on `regCM3_CM_GAMCOR_RAMA_OFFSET_R_BASE_IDX` without the paired `regCM3_CM_GAMCOR_RAMA_OFFSET_R` macro, which is on line 8103 just before the requested range. A merger must preserve this split pair.
- The chunk ends on `regDIG1_DIG_FE_CNTL` without its `regDIG1_DIG_FE_CNTL_BASE_IDX`, which follows on line 10762. A merger must not treat DIG1 as complete from this chunk alone.
- Every complete register in the chunk follows the paired invariant: one offset macro and one `_BASE_IDX` macro. Missing or duplicated pairs would break generated register tables and register access macros.
- All visible `_BASE_IDX` values are `2`. Changing one macro to a different base index would likely route that register through a different MMIO base table even if the offset value remains unchanged.
- Many hardware blocks are repeated by instance with similar names and small offset deltas. Instance mix-ups such as `OTG1` versus `OTG2`, `APG0` versus `APG1`, or `DP_AUX3` versus `DP_AUX4` would compile but program the wrong pipe/link.
- Some address blocks declare a local base address of `0x0` while emitted register offsets are nonzero generated offsets. Consumers should use the generated macro/base-index mechanism rather than recomputing offsets from comments.
- Interrupt-like registers appear across HPD, AUX, OTG vertical interrupt, underflow, watchdog, DP IRQ, and audio/status paths. This offset header does not encode write-one-to-clear behavior, ack/mask polarity, ordering constraints, or required polling delays.
- Debug/index/data register pairs appear in CM3, DCOH, FMT, OTG, DIO, DIG, APG, DP, and perfmon families. Callers must serialize indexed access where hardware requires it; the header exposes only addresses.
- Display timing and link-training registers are safety-sensitive for active displays. Wrong offsets can cause link loss, blanking, incorrect timing, underflow, or stale interrupt state.

## Unresolved Cross-Chunk References

- Lines before 8104 contain the start of the CM3 color-management block, including the address-block comment at line 8027 and earlier CM3 controls, CSC coefficients, biases, gamma-control, and the offset macro paired with the first line of this chunk.
- Lines after 10761 contain the rest of the DIG1 front-end/HDMI/packet/debug register family and likely further DIG/DP/VPG/APG/DME instances.
- The include guard closing and any later address blocks are outside this chunk.
- Companion mask/shift definitions, reset values, legal enumerations, and hardware programming order are not visible here and must be resolved from generated `_sh_mask.h` headers, ASIC documentation, or downstream AMDGPU display code.
- Active runtime users are outside this header. Determining which offsets are exercised for a given ASIC path requires inspecting DCN 4.2 register tables and display link, timing, color, audio, and perfmon programming code.
