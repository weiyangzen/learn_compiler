# Chunk Research: chunk_992f1c39529b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 7766-11656

## Scope

This chunk is a generated-style AMD DCE 10.0 register field mask header region. It contains only C preprocessor `#define` constants, using the consistent naming form `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. There are no function definitions, types, variables, includes, conditionals, or executable statements in this range.

The chunk starts inside `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2`: line 7766 is the shift macro for `DCFE1_PERFMON_COUNTER1_INT_TO_UC_EN`, while its matching mask macro is immediately before the requested range. The chunk ends inside `PLL_CNTL`: line 11656 defines `PLL_ANTIGLITCH_RESETB__SHIFT`, and later `PLL_CNTL` fields continue after the requested range.

## APIs and Data Definitions

The visible "API" is a large set of compile-time constants for clients that read, modify, or compose DCE register values. Each field generally appears as a pair:

- `..._MASK`: a bit mask already positioned within a 32-bit register value.
- `...__SHIFT`: the least-significant bit position for that field.

Major register areas covered by this chunk:

- DMCU performance-monitor interrupt routing at lines 7766-8340:
  - `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2` through `MASK5` for enabling counter and counter-off interrupts toward the display microcontroller.
  - `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5` for selecting XIRQ/IRQ routing of those same counter interrupt sources.
  - `DMCU_PERFMON_INTERRUPT_TO_HOST_EN_MASK1` through `MASK5` for enabling performance-monitor interrupts toward the host.
  - The repeated fields cover `DCI`, `DCO`, `DCCG`, `DCFE0` through `DCFE5`, `WB`, `DCRX`, and `DCFEV` performance counter blocks.
- DMCU DisplayPort receiver interrupt state and routing at lines 8341-8572:
  - `DMCU_DPRX_INTERRUPT_STATUS1` exposes status bits for DP sink/receiver link training, aux, payload, audio/video, HPD, timer, generic, and DMCU source events.
  - `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1` and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` provide enable and XIRQ/IRQ select bits for those receiver interrupt sources.
- DisplayPort link, stream, physical-layer, secondary-packet, and MST controls at lines 8573-8874:
  - Link and stream registers include `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_LINK_FRAMING_CNTL`, `DP_VID_TIMING`, `DP_VID_N`, `DP_VID_M`, `DP_VID_MSA_VBID`, and `DP_VID_INTERRUPT_CNTL`.
  - DPHY registers include training pattern, symbol, 8b/10b, PRBS, scrambling, CRC, MST CRC, and fast-training fields.
  - Secondary-data and MST registers include `DP_SEC_CNTL`, framing registers, audio M/N readback registers, timestamp, packet control, `DP_MSE_RATE_*`, `DP_MSE_SAT*`, and MSE timing/misc fields.
  - `DP_TEST_DEBUG_*` and `DP_FE_TEST_DEBUG_*` expose index/data debug accessors.
- AUX channel controls and status at lines 8875-9224:
  - `AUX_CONTROL`, `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, and `AUX_INTERRUPT_CONTROL` define software AUX transaction control, arbitration, and interrupt masking.
  - `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_SW_DATA`, and `AUX_LS_DATA` expose AUX transaction state and payload fields.
  - `AUX_DPHY_*` controls/status cover AUX PHY transmit/receive behavior.
  - `AUX_GTC_SYNC_*` registers cover global time-code sync control, errors, controller status, sync status, sync data, and phase-offset override.
  - `DP_AUX_DEBUG_A` through `DP_AUX_DEBUG_Q` expose full-width debug readback/data fields.
- DVO, frame-buffer compression, formatter, line-buffer, and MVP blocks at lines 9225-10174:
  - DVO macros cover enable, source select, output, control, CRC, FIFO error status, and debug index/data fields.
  - FBC macros cover compression control/mode, idle masks, start/stop delay, debug registers, indirect LUT entries, CSM region offsets, client-region mask, CSR debug access, misc control, status, and test debug.
  - FMT macros cover component clamp, dynamic expansion, output control, forced output data, bit depth, dithering seeds and pattern control, CRC generation/signature fields, and debug selectors.
  - `LB_*` and `LBV_*` macros cover line-buffer data formats, memory control/status, vertical line/vblank status, sync reset, color keying, urgency, buffer status, and debug registers. `LBV` adds chroma-related counter fields.
  - MVP macros cover AFR flip mode/FIFO, flip line insertion, MVP control registers, FIFO status, slave status, in-band counters, black keyer, CRC, receive counters, and debug registers.
- Scalar, viewport, color-management, gamma, and unpacked graphics-plane controls at lines 10175-10990:
  - `SCL_*` and `SCLV_*` macros define coefficient RAM selection/tap data, modes, taps, filter scale ratios and initial phases, rounding offsets, update controls, viewport starts/sizes, overscan, mode-change detection, and debug fields.
  - `COL_MAN_*`, `INPUT_CSC_*`, `OUTPUT_CSC_*`, `PRESCALE_*`, `DENORM_CLAMP_*`, and `GAMMA_CORR_*` macros define color-management update, color-space conversion matrices, prescale, denormal clamp ranges, gamma LUT access, and two gamma-region sets.
  - `UNP_*` macros define unpacked graphics enable/control, swap control, primary/secondary luma/chroma surface addresses and high parts, pitch, offsets, coordinates, update, in-use address reporting, DFQ status/control, interrupts, stereo sync flip, CRC, rotation, and debug fields.
- Legacy VGA/DAC/indexed register and VGA control macros at lines 10991-11554:
  - Generic VGA sequencer/CRTC/graphics/attribute fields include `GENMO_*`, `GENFC_*`, `GENS*`, `DAC_*`, `SEQ*`, `CRT*`, `GRA*`, and `ATTR*`.
  - VGA high-level controls include render control, source select, sequencer reset control, mode control, surface pitch/height, memory base and display buffer surface addresses, HDP/cache control, per-pipe `D1VGA_CONTROL` through `D6VGA_CONTROL`, status, interrupt control/status/clear, main/test control, page address registers, and debug index/data fields.
- Analog output and PLL setup at lines 11555-11656:
  - `BPHYC_DAC_MACRO_CNTL` and `BPHYC_DAC_AUTO_CALIB_CONTROL` define DAC analog white level/fine control, bandgap adjustment, monitor/core monitor, calibration enable/mask/wait, and calibration completion.
  - `PLL_REF_DIV`, `PLL_FB_DIV`, `PLL_POST_DIV`, `PLL_SS_AMOUNT_DSFRAC`, `PLL_SS_CNTL`, `PLL_DS_CNTL`, `PLL_IDCLK_CNTL`, and the beginning of `PLL_CNTL` define display PLL divisors, spread-spectrum controls, delta-sigma controls, ID clock enables/drive strengths, and early PLL reset/power/reference-clock fields.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor simply substitutes constants into C code that includes this header.

The implied hardware-control flow is external:

- Consumers choose a DCE register, clear or set fields using the visible masks, shift values into position using the visible shifts, and perform MMIO reads/writes elsewhere.
- Interrupt programming is represented as parallel status, enable-mask, host/UC routing, and XIRQ/IRQ-select fields, but actual interrupt acknowledgement and dispatch live outside this header.
- Indexed debug and legacy VGA-style registers use index/data macro pairs, but the sequencing of writes to index registers and reads/writes of data registers is not encoded here.

## State and Invariants

All visible state is immutable compile-time register layout state.

Important invariants:

- Most fields have exactly one mask and one shift macro. Consumers depend on the mask and shift describing the same bitfield.
- Many single-bit fields use masks such as `0x1`, `0x2`, `0x4`, and shifts `0x0`, `0x1`, `0x2`; wider fields use contiguous masks such as `0x3`, `0x30`, `0xff`, `0x3ff`, or `0xffffffff`.
- DMCU performance-monitor interrupt groups are patterned by source block and counter number. Counter 0-7 fields usually occupy bits 0-23 in groups of eight, while counter-off fields appear at higher bits such as 24-26.
- Per-instance display-pipe macros are duplicated across numeric pipes and planes, for example `D1VGA_CONTROL` through `D6VGA_CONTROL`, `DCFE0` through `DCFE5`, and luma/chroma `_L`/`_C` graphics-plane address fields.
- Several registers expose full-width data fields with mask `0xffffffff` and shift `0`, especially debug and address/data registers.
- Status, clear, mask, and enable registers have related names but may have different read/write side effects in hardware. This chunk provides only bit layout, not access semantics.

## Dependencies

The chunk depends on external context for meaning:

- Register address definitions are not in this chunk. They are expected to come from the paired DCE 10.0 register offset headers, commonly named alongside this file in `asic_reg/dce`.
- MMIO accessor helpers, read-modify-write helpers, and field composition macros in the AMDGPU/DC driver consume these `_MASK` and `__SHIFT` constants.
- Hardware semantics come from the DCE 10.0 ASIC register specification. This header does not define legal enum values, reset values, side effects, timing requirements, or sequencing requirements.
- Display subsystems referenced by names in this chunk include DMCU, DisplayPort, AUX, DVO, FBC, FMT, LB/LBV, MVP, SCL/SCLV, color management, UNP graphics, VGA, DAC, and PLL blocks.
- The file is likely generated from AMD register metadata. Keeping it synchronized with the corresponding address header and generated register model is more important than local formatting style.

## Risks

- Incorrect masks or shifts can compile cleanly but program the wrong hardware bits, causing display bring-up failures, incorrect interrupt routing, bad link training, corrupted scanout, or analog/PLL misconfiguration.
- The chunk starts and ends mid-register-family, so local validation cannot prove pair completeness for `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2` or `PLL_CNTL`.
- Repeated field patterns make copy/paste and off-by-one mistakes hard to spot, especially across counter numbers, display pipe numbers, luma/chroma variants, and status/enable/select register families.
- Status and clear registers may use write-one-to-clear or latched read semantics, but those side effects are not visible in this header. A consumer using these masks without the hardware programming guide can acknowledge or mask interrupts incorrectly.
- The PLL and DAC fields affect analog and clocking behavior. Wrong encodings may produce unstable clocks or invalid output timing even though the bitfield operation itself is syntactically correct.
- Full-width masks such as `0xffffffff` leave no room for field isolation mistakes; consumers must still ensure that the target register is safe to overwrite as a whole.
- Debug index/data pairs and legacy VGA indexed registers require external access ordering. These macros do not prevent races or incorrect index selection.

## Unresolved Cross-Chunk References

- The matching mask for line 7766, `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2__DCFE1_PERFMON_COUNTER1_INT_TO_UC_EN_MASK`, is before this chunk.
- The rest of `PLL_CNTL` after `PLL_ANTIGLITCH_RESETB__SHIFT` is in the next chunk, including additional PLL control/status fields visible just past line 11656.
- Register offset macros and any register-list structures for all names in this chunk are outside the requested range.
- The users that compose these masks into MMIO operations are outside this header chunk.
- Legal field value enumerations, reset values, and hardware side effects for interrupt, AUX, DP, FBC, scaler, VGA, DAC, and PLL registers are not visible here.
