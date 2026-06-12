# Chunk Research: chunk_fcc7fd2944a8_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 35000-37396

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 shift/mask header. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used to access fields in DisplayPort and DIG/HDMI display-engine registers.

The range is data-only preprocessor content. It has no functions, structs, enums, inline helpers, loops, branches, or direct MMIO reads/writes. It contains 2,172 visible `#define` lines across 217 visible register names. The chunk starts inside the `DP2_DP_DPHY_FAST_TRAINING_STATUS` field group, covers the tail of the DP2 DisplayPort encoder block, all visible DIG2 front-end/HDMI/TMDS definitions, all visible DP3 DisplayPort encoder definitions, and then begins the DIG3 front-end block. It ends mid-register at `DIG3_HDMI_METADATA_PACKET_CONTROL`, before that register's remaining shifts and masks.

Visible address-block comments divide the content into:

- Continuation of `dce_dc_dio_dp2_dispdec`, from DP2 fast-training status through DP2 link-symbol count controls.
- `dce_dc_dio_dig2_dispdec`, covering DIG2 front-end, FIFO, HDMI packet/audio/generic packet, AFMT, back-end, TMDS, and version registers.
- `dce_dc_dio_dp3_dispdec`, covering DP3 link, video stream, DPHY, secondary-data packet, MST/MSE, ALPM, GSP, and symbol-count registers.
- Start of `dce_dc_dio_dig3_dispdec`, covering DIG3 front-end/FIFO/test-pattern fields and the first two HDMI metadata packet control shifts.

## APIs And Data Defined

- The public API is a set of generated macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the low bit used when packing or extracting a field. Examples visible in this chunk include `DP2_DP_SEC_CNTL__DP_SEC_STREAM_ENABLE__SHIFT`, `DIG2_HDMI_CONTROL__HDMI_DEEP_COLOR_DEPTH__SHIFT`, and `DP3_DP_DPHY_FAST_TRAINING_STATUS__DPHY_FAST_TRAINING_STATE__SHIFT`.
- `_MASK` constants define the field's bit coverage in a 32-bit register. Examples include `DP2_DP_MSE_RATE_CNTL__DP_MSE_RATE_Y_MASK`, `DIG2_TMDS_DCBALANCER_CONTROL__TMDS_DCBALANCER_EN_MASK`, and `DP3_DP_AUXLESS_ALPM_CNTL5__DP_ALPM_WAKEUP_INTERRUPT_LINE_NUM_MASK`.
- Field widths vary from single-bit enables/status flags through packed counters and line numbers to full-register results such as `DP2_DP_DPHY_CRC_RESULT2__DPHY_CRC_RESULT_MASK 0xFFFFFFFFL` and DP3 CRC result equivalents.
- Register families repeated across DP2 and DP3 preserve the same field layout for per-instance programming. Examples include `DP*_DP_SEC_CNTL*`, `DP*_DP_MSE_*`, `DP*_DP_ALPM_CNTL`, `DP*_DP_GSP8_CNTL` through `DP*_DP_GSP11_CNTL`, and `DP*_DP_AUXLESS_ALPM_CNTL*`.
- DIG2 and the beginning of DIG3 expose similar front-end field layouts for source selection, clock/reset control, output CRC, test pattern generation, random pattern seed, and FIFO calibration/status.
- DIG2-specific HDMI/TMDS fields cover HDMI control/status, metadata, audio/ACR packets, VBI and infoframe controls, generic packet payload controls, deep-color/general-control fields, ACR N/CTS values and readback status, AFMT enable, back-end clock/output control, TMDS control characters, sync patterns, control-bit generation, and DC balancing.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through callers that token-paste register and field names into register-access helpers.

The typical consuming flow is:

1. DCN 3.6.0 code includes `dcn_3_6_0_offset.h` and this `dcn_3_6_0_sh_mask.h` header.
2. Register-list macros or hand-written helpers name a register and field.
3. Helper macros such as `FD_MASK(reg, field)`, `FD_SHIFT(reg, field)`, `SR(...)`, `SRI(...)`, and related register-table builders expand those names into offset, mask, and shift constants.
4. Runtime display code uses the resulting tables to update MMIO fields for DisplayPort link setup, secondary-data packets, HDMI packet generation, FIFO reset/calibration, audio timing, interrupt acknowledgement, or status polling.

Because the content is compile-time data, a bad mask or shift does not create a branch locally; it causes consuming code to read, write, poll, clear, or acknowledge the wrong register bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no side effects.
- Its constants describe mutable hardware state in DP2, DP3, DIG2, and the beginning of DIG3 display blocks.
- DP2/DP3 DisplayPort state represented here includes link/framing status, video stream timing, DPHY training and CRC state, secondary-data packet enable/send/pending/deadline state, audio M/N values, MST/MSE slot-allocation tables, DSC enable, double-buffer status, VBID metadata, ALPM/auxless ALPM sleep and wake timing, GSP packet controls, and stream/link symbol counters.
- DIG2/DIG3 display front-end state represented here includes source selection, clock enable and soft reset, output CRC controls/results, test-pattern generation, random pattern seed, FIFO enable/reset/error and calibration values, and metadata packet timing.
- DIG2 HDMI/TMDS state represented here includes scrambling/deep-color controls, HDMI error and status flags, audio/ACR packet control, generic packet enable/send/status/deadline fields, ACR N/CTS programming and readback, AFMT mode, back-end enable/reset, TMDS control characters, sync character patterns, generated control bits, and DC balancer controls.
- Several fields are event or handshake style state (`*_PENDING`, `*_MISSED`, `*_ACK`, `*_CLEAR`, `*_STATUS`, `*_OCCURRED`). Consumers must use the matching mask/shift with the hardware's expected write-one-to-clear or acknowledgement behavior from the register specification.

## Dependencies

- Direct include users for this exact generated header include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; this chunk supplies field positions and masks, while the offset header supplies register addresses and base indexes.
- `reg_helper.h` and local register-list macros consume these definitions through token pasting. In `dmub_dcn36.c`, `DMUB_SF(reg, field)` expands into `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)`. In `irq_service_dcn36.c`, `IRQ_REG_ENTRY` style macros paste block, instance, register, and field names into mask constants.
- Runtime modules that program DCN stream encoders, audio/AFMT, HDMI packets, DP link training, MST/MSE, ALPM, IRQ, and DMUB register tables depend on these macros through resource-constructed register tables rather than necessarily referencing every macro literally.
- Adjacent generated headers for nearby ASICs, such as DCN 3.2 and DCN 3.5 variants, have similar naming patterns but not necessarily identical fields. The DCN 3.6.0 values in this chunk are the ASIC-specific contract.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any shift or mask change can silently corrupt MMIO field access while still compiling.
- Mask and shift pairs must agree. A mask that does not match the documented shift/width will mis-pack writes or misread status fields.
- Token-pasting consumers require exact macro names. Renaming a register prefix, field component, `_MASK` suffix, or `__SHIFT` suffix breaks builds or register-table initialization.
- Per-instance prefixes are semantically important. DP2 and DP3, and DIG2 and DIG3, intentionally duplicate many field layouts with different register names; copying a field under the wrong instance prefix can target the wrong encoder path.
- Some fields encode hardware handshakes or status latches, such as packet send pending/deadline missed, ALPM interrupt clear/status, fast-training completion acknowledgement, and GSP double-buffer pending bits. Incorrect masks can cause missed interrupts, stuck polling, or unintended acknowledgement of hardware events.
- Packed multi-bit controls require preserving reserved holes. Examples include MSE rates, SAT slot counts, HDMI generic packet lines, ALPM timing intervals, FIFO levels, and TMDS generated control fields.
- This requested line range is not a complete standalone header. It starts after the first two `DP2_DP_DPHY_FAST_TRAINING_STATUS` shifts and ends before the rest of `DIG3_HDMI_METADATA_PACKET_CONTROL`.
- The file is generated-style hardware definition data; manual cleanup, sorting, or deduplication would be risky because apparent repetition is often required by instance-specific register tables.

## Unresolved Cross-Chunk References

- Lines before 35000 contain the beginning of `DP2_DP_DPHY_FAST_TRAINING_STATUS`, including `DPHY_FAST_TRAINING_STATE__SHIFT` and `DPHY_FAST_TRAINING_COMPLETE_OCCURRED__SHIFT`, plus the immediately preceding DP2 DPHY CRC and fast-training control groups.
- Lines after 37396 contain the rest of `DIG3_HDMI_METADATA_PACKET_CONTROL`, including `HDMI_METADATA_PACKET_MISSED`, `HDMI_METADATA_PACKET_LINE`, and the corresponding masks, followed by the rest of DIG3 HDMI/TMDS definitions.
- Offsets and base indexes for all visible registers are outside this chunk in `dcn_3_6_0_offset.h`; absolute MMIO addresses cannot be resolved from this shift/mask chunk alone.
- Register-list definitions that decide which of these fields are actually loaded into DCN 3.6 runtime tables are in other source and header files, especially DCN resource, stream encoder, AFMT/audio, IRQ, and DMUB code.
- Hardware semantics for reserved bits, write-one-to-clear fields, valid enumerated values, and reset defaults are not present in this generated mask header and must come from the ASIC register specification or consuming driver logic.
