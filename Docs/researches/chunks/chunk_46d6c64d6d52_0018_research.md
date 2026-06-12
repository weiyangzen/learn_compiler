# Chunk Research: chunk_46d6c64d6d52_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 37672-39891

## Scope

This chunk is a generated DCN 3.5.0 register shift/mask header slice. It starts inside the `DC_PERFMON19` performance monitor register group at `DC_PERFMON19_PERFCOUNTER_CNTL2` and ends inside the `DP_DPHY_SYM320` DisplayPort DPHY/SYM32 register group at `DP_DPHY_SYM320_DP_DPHY_SYM32_CRC_STATUS`.

The content is data-only C preprocessor material. It contains no functions, structs, enums, inline helpers, branches, loops, or executable statements. The visible API is 2,218 `#define` constants: 1,109 `__SHIFT` macros and 1,109 `_MASK` macros.

## APIs And Data Defined

- The public surface is a set of field constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode the starting bit position for a hardware field.
- `_MASK` macros encode the field mask for a 32-bit register value, generally as hexadecimal constants with an `L` suffix.
- This header is consumed together with the matching DCN 3.5.0 offset header; offsets identify MMIO registers, while this chunk identifies how values are packed into and unpacked from those registers.

Major visible register families:

- `DC_PERFMON19`, `DC_PERFMON20`, and `DC_PERFMON21`: performance counter control, secondary control, per-counter state, global perfmon control, count-off interrupt control, current-value interrupt/status fields, and low/high readback fields.
- `DSC_TOP3`, `DSCCIF3`, and `DSCC3`: Display Stream Compression clock control, input interface configuration, DSC slice/rate/PPS fields, interrupt/status bits, memory power controls, squared error and maximum absolute error readbacks, and rate-buffer fullness counters.
- `DWB` and `FC`: display writeback clock, memory power, flow-control/window/source geometry, update, CRC, output format, overflow, host-read, HDR multiplier, gamut remap, and output gamma LUT/region programming fields. The `DWB_OGAM_RAMA_*` and `DWB_OGAM_RAMB_*` blocks describe two banks of output-gamma ramp state.
- `DCHVM`: display VM control, clock, memory, RIOMMU control, and RIOMMU status fields.
- `DP_STREAM_ENC0`: stream encoder clock, pixel/audio mux, clock-ramp FIFO status/control, and spare fields.
- `APG0`: audio packet generator reset/control, debug generator, packet control, audio CRC control/result, status, memory power, and spare fields.
- `DME5`: display metadata engine control and memory power fields.
- `VPG5`: video packet generator generic packet access/data, frame-update and immediate-update controls for generic stream packet slots 0-14, generic status, memory power, ISRC packet access/data, and MPEG info bytes.
- `DP_SYM32_ENC0`: DisplayPort SYM32 stream encoding fields for video FIFO, MSA double buffering, pixel format, MSA payload words, generic secondary data packet controls, SDP audio, metadata packets, VBID/stream/panel replay controls, video CRC, memory power, and spare fields.
- `DP_LINK_ENC0`: DisplayPort link encoder clock and spare fields.
- `DP_DPHY_SYM320`: DisplayPort DPHY/SYM32 control/status, stream allocation table update, virtual-channel rates and slot assignments, test-pattern/PRBS/custom pattern controls, error status, symbol override, and CRC configuration/status fields.

## Control Flow

There is no direct runtime control flow in this chunk. Runtime behavior is affected indirectly when DCN 3.5 display code uses these macros through register helper layers.

The usual consuming flow is:

1. DCN 3.5 code includes `dcn_3_5_0_offset.h` and `dcn_3_5_0_sh_mask.h`.
2. Register tables or helper macros bind symbolic register names to offsets and field names to the matching `__SHIFT` and `_MASK` constants.
3. MMIO helpers read, write, or update registers by clearing a field mask and shifting the new value into place, or by masking readback/status values.
4. Hardware blocks react to the programmed fields: perfmon counters count selected events, DSC/DSCC compresses streams, DWB captures/scales/color-converts output, VPG/DME/APG emit metadata/audio packets, and DP SYM32/DPHY blocks encode and validate DisplayPort stream symbols.

Several visible fields influence polling or interrupt-driven consumer control flow by naming convention: `*_STATUS`, `*_INT_EN`, `*_INT_STATUS`, `*_ACK`, `*_UPDATE_PENDING`, `*_RESET_DONE`, `*_FIFO_ERROR`, `*_CRC_DONE`, and DP DPHY error bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants are compile-time data used to construct MMIO writes and decode MMIO reads.
- Consumer writes can change hardware state in performance monitoring, DSC setup, DWB capture/output color pipeline, display VM clock/memory behavior, DP stream and link encoding, packet generation, audio packet generation, metadata generation, and DP DPHY test/CRC behavior.
- Consumer reads can observe hardware state such as perfmon current values and interrupt flags, DSC error/fullness counters, DWB overflow and gamma state, DCHVM/RIOMMU status, APG/VPG status, DP FIFO/reset status, DP stream CRC values, and DP DPHY allocation/error/CRC status.
- Fields with `ACK`, `CLR`, `RESET`, `UPDATE`, and interrupt names are side-effect sensitive in consuming code; the header exposes bit positions but not read/write/clear semantics.

## Dependencies

- The matching register-address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`.
- Direct repo consumers of `dcn_3_5_0_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`, which initializes DCN 3.5 register tables for DMUB service code.
- Related DCN 3.5 DMUB declarations live in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.h`; the service object stores offset, shift, and mask tables.
- Register helper conventions in AMD display code depend on exact macro spelling and token pasting: register prefix, double-underscore field separator, `__SHIFT` suffix, and `_MASK` suffix are part of the API.
- This file is ASIC-version-specific. Neighbor headers such as other `dcn_*_sh_mask.h` files may have similar field families, but these numeric shifts and masks are the DCN 3.5.0 contract.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A single wrong bit shift or mask can silently program or decode the wrong hardware field while still compiling cleanly.
- The line range starts after the beginning of `DC_PERFMON19_PERFCOUNTER_CNTL`; this chunk contains `DC_PERFMON19_PERFCOUNTER_CNTL2` and later fields, but not the full `DC_PERFMON19` block.
- The line range ends before `DP_DPHY_SYM320_DP_DPHY_SYM32_CRC_COUNT`; the DP DPHY CRC group is incomplete at this chunk boundary.
- Repeated families must remain instance-consistent. `DC_PERFMON19/20/21`, DSCC instance 3, VPG instance 5, and DP instance 0 names identify physical hardware instances; cross-copying an instance prefix would create a valid macro name pattern with the wrong target.
- Large packed registers such as `DSCC3_DSCC_INTERRUPT_CONTROL_STATUS`, `VPG5_VPG_GSP_*_UPDATE_CTRL`, `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL*`, and `DP_DPHY_SYM320_DP_DPHY_SYM32_SYMBOL_OVERRIDE` pack many adjacent fields. Off-by-one shifts or mismatched masks would affect neighboring status, enable, or packet-selection bits.
- Some masks span high bits, for example `0xE0000000L`, `0xF0000000L`, and `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations when composing values, even though this header itself only defines constants.
- Status/acknowledge/interrupt masks should not be treated as ordinary writable configuration bits without consulting the hardware contract; naming alone does not encode whether a field is read-only, write-one-to-clear, latched, or self-clearing.
- DWB output-gamma ramp definitions are dense and repetitive across RAM A/RAM B and color channels. A local mechanical edit could preserve macro syntax while corrupting the LUT bank, region, offset, base, or slope mapping.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of the `DC_PERFMON19` register group, including `DC_PERFMON19_PERFCOUNTER_CNTL` definitions immediately before line 37672.
- The following chunk continues the `DP_DPHY_SYM320` CRC block with `DP_DPHY_SYM320_DP_DPHY_SYM32_CRC_COUNT`, then proceeds into later stream encoder and audio packet generator instances.
- Absolute register offsets and base indices are outside this chunk and must be resolved from `dcn_3_5_0_offset.h`.
- Legal enumerated values, reset defaults, access permissions, and write-one-to-clear behavior are not defined in this generated shift/mask chunk. Those semantics must come from AMD hardware documentation or from the consuming display driver code.
- This chunk does not include the generator source for the register database, so it cannot independently prove that the DCN 3.5.0 constants match the ASIC specification.
