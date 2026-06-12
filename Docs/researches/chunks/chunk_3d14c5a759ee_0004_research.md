# Chunk Research: chunk_3d14c5a759ee_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Line range: 11772-15239

## Overview

This chunk is a generated AMD DCE 11.0 register bitfield header segment. It contains only C preprocessor `#define` constants for register-field masks and field shifts. No functions, types, inline helpers, includes, comments, conditionals, or executable statements are defined in this range.

The visible range covers 539 register macro groups. It begins in the middle of `UNIPHY_POWER_CONTROL`, continues through UNIPHY PLL/test/calibration, DPG/DPGV display pipe arbitration and watermark controls, a large Azalia/HD-audio register block, blender/writeback/conversion/DCFE/HPD/scratch registers, and ends in the middle of the display interrupt status continuation chain at `DISP_INTERRUPT_STATUS_CONTINUE3`.

## APIs

The only API surface is macro names consumed by AMDGPU display code and other generated register-access helpers:

- Every normal field exposes a `<REGISTER>__<FIELD>_MASK` constant and a matching `<REGISTER>__<FIELD>__SHIFT` constant.
- Full-width or pass-through fields use masks such as `0xffffffff` with shift `0x0`, for example DCO scratch registers and several debug/data registers.
- Register groups are encoded in macro names; this chunk does not provide register addresses. Address macros are expected from companion generated headers such as offset/header files for the same ASIC family.
- Some field names intentionally include `MASK` as part of the hardware field name, yielding identifiers like `DPG_WATERMARK_MASK_CONTROL__URGENCY_WATERMARK_MASK_MASK`.
- Macros are integer constants suitable for bit extraction and update patterns such as `(value & FIELD_MASK) >> FIELD__SHIFT` or `(field << FIELD__SHIFT) & FIELD_MASK`.

Major visible API families:

- `UNIPHY_*`: PLL divider/control/spread-spectrum, data synchronization, BIST/test output, TMDP impedance/resistance calibration, test-pattern generator, and debug fields.
- `DPG_*` and `DPGV0_*`/`DPGV1_*`: display pipe arbitration, urgency, DPM, stutter, NB pstate, repeater, debug, and test-index/data fields.
- `AZROOT_*`, `AZENDPOINT_*`, `AZALIA_*`, `GLOBAL_*`, `CORB_*`, `RIRB_*`, `OUTPUT_STREAM_DESCRIPTOR_*`: HD-audio/Azalia controller, codec, command ring, response ring, stream descriptor, CRC, DMA, payload, and interrupt bitfields.
- `AZALIA_F0_*` and `AZALIA_F2_*`: codec converter, pin, input converter, input pin, multichannel, channel status, HBR, lipsync, sink information, hotplug, and LPIB snapshot fields.
- `BLND_*`, `WB_*`, `CNV_*`: blender, writeback, conversion window, CSC matrix/clamp/CRC, debug, soft reset, and input-select fields.
- `DCFE_*` and `DCFEV_*`: frontend clock gating, soft reset, debug selection, memory power control/status, and video frontend/DMIFV memory power fields.
- `DC_HPD_*`, `DCO_SCRATCH*`, `DCE_VCE_CONTROL`, `DISP_INTERRUPT_STATUS*`: hotplug-detect status/control/timing, scratch registers, VCE pipe selection, and global display interrupt status bits.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor processes the visible lines linearly as macro definitions.

The only control-like behavior is implicit in how downstream register code uses these constants:

- Enable/ack/status fields, such as `DC_HPD_INT_CONTROL__DC_HPD_INT_ACK`, `BLND_UNDERFLOW_INTERRUPT__BLND_UNDERFLOW_INT_ACK`, `INTERRUPT_CONTROL`, and `INTERRUPT_STATUS`, are likely written or read by interrupt handlers.
- Clock, reset, and power fields, such as `DCFE_CLOCK_CONTROL`, `DCFE_SOFT_RESET`, `DCFE_MEM_PWR_CTRL`, `AZALIA_MEM_PWR_CTRL`, and `WB_EC_CONFIG`, are likely used in hardware bring-up, power management, or suspend/resume paths.
- Status chains use continuation bits: `DISP_INTERRUPT_STATUS` points to `DISP_INTERRUPT_STATUS_CONTINUE`, which points onward through `CONTINUE2`, `CONTINUE3`, and later continuation registers. This is represented only by bit macros, not by code in this chunk.

## State

The chunk contributes static compile-time state describing the layout of DCE 11.0 hardware registers. Each macro pair defines the bit position and bit mask for a hardware register field; no storage is allocated in this header.

Important state represented in this range:

- UNIPHY PLL and physical-link state: PLL enable/reset/clock/reference divider fields, spread-spectrum controls, synchronization state, BIST error/status, transmitter impedance calibration controls, and test-pattern state.
- Display pipe watermarks and low-power policy: urgency watermarks, stutter/self-refresh controls, MCLK/NB pstate change controls, and DPG/DPGV variants for primary/video paths.
- Azalia controller state: global capabilities/control/status, interrupts, CORB/RIRB DMA rings, immediate command/response registers, stream descriptor control/status/format/BDL pointers, DMA position, wall-clock counters, stream synchronization, and payload capabilities.
- Codec-visible audio state: F0/F2 converter formats, channel/stream IDs, digital converter controls, pin sense/configuration, channel allocation, audio descriptors, multichannel enables, HBR/lipsync, speaker allocation, sink description, hotplug, LPIB snapshots, wireless display IDs, and keepalive fields.
- CRC/debug/test state: Azalia input/output CRC selectors/results/channels, test debug index/data registers, latency counters, stream debug, blender/converter debug and CRC fields.
- Pixel processing and writeback state: blender mode/global gain/alpha/stereo controls, update locks/status, writeback enable/configuration, conversion window/source sizes, CSC coefficients, clamps, and CRC signatures.
- DCFE/DCFEV frontend power and reset state: clock gate disable bits, soft-reset bits, memory force/disable/mode/status fields for DCP, SCL, LB, BLND, cursor, color management, and DMIFV luma/chroma memories.
- Hotplug and interrupt state: HPD sense/delayed sense/RX interrupt/timer fields, HPD ack/polarity/enable bits, fast-train/toggle filter settings, DCO scratch registers, and display interrupt bits for CRTC/DIG/HPD/AUX/ABM/DMCU/WB-related events.

## Dependencies

This header slice depends on the surrounding generated AMDGPU register-header ecosystem:

- Register address definitions for the same symbolic register names must come from companion generated files; this chunk only provides masks and shifts.
- Downstream code must include this file before using these DCE 11.0 field macros in register read-modify-write helpers.
- Naming consistency is a dependency: generated accessors and handwritten driver code expect exact `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` spellings.
- Hardware semantics are external to this file. The chunk records bit placement, but not valid enum values, reset values, side effects, write-one-to-clear behavior, or sequencing rules.
- The display interrupt continuation macros depend on adjacent continuation register groups outside the requested range to represent the full interrupt bitmap.

## Risks

- Manual edits are high risk because this is generated hardware-description data. A one-bit mask or shift error can silently program the wrong register field.
- The chunk boundaries split semantic register groups: line 11772 starts after earlier `UNIPHY_POWER_CONTROL` fields, and line 15239 stops before `DISP_INTERRUPT_STATUS_CONTINUE3` completes.
- Field names containing `MASK_MASK` are easy to misread as generator mistakes, but they are valid when the hardware field itself ends in `_MASK`.
- Some groups have repeated patterns across DPG, DPGV0, and DPGV1, or across F0/F2 and input/output Azalia paths. Mechanical copy/paste or deduplication could accidentally collapse distinct register namespaces.
- Interrupt and status fields may have side effects when written in hardware, but this header does not encode access type. Callers need the register programming guide or existing driver conventions.
- Full-width masks such as `0xffffffff` must be handled with unsigned-width care in consumers; signed integer promotion mistakes can affect comparisons or shifts in nonstandard helper code.
- The macro list has no include guards or context visible in this chunk; correctness of guard structure and generated file ordering is resolved outside the requested lines.

## Unresolved Cross-Chunk References

- `UNIPHY_POWER_CONTROL` begins before line 11772. Earlier fields such as power-down/reset/bias controls are outside this chunk and are needed for the complete register layout.
- `DISP_INTERRUPT_STATUS_CONTINUE3` continues after line 15239. The requested range includes only the beginning of the CRTC4/DIGD/HPD4/AUX4/BUFMGR/WBSCL/CRTC3 interrupt continuation fields; the rest of the same register and later continuation registers are outside this chunk.
- Register offsets, reset values, enum meanings, and access semantics are not present in this mask/shift slice and must be resolved from companion generated headers, hardware docs, or downstream driver usage.
- Any code paths that use these macros, including AMDGPU display initialization, audio setup, HPD interrupt handling, writeback, and power-management flows, are outside this chunk.
