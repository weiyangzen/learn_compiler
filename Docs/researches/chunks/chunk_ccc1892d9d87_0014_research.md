# Chunk Research: chunk_ccc1892d9d87_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 32556-34953

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 shift/mask register header. It contains only C preprocessor `#define` constants for register bit positions and bit masks. There are no functions, structs, enums, executable statements, or include directives in this line range.

The visible range starts inside the `DP3_DP_DPHY_CNTL` register group, after the shift macros for that register were defined in the previous chunk. It then covers the rest of the DP3 DisplayPort/DIO field definitions, all of the DIG3 display encoder/HDMI/TMDS field definitions, all of the DP4 DisplayPort/DIO field definitions, and the beginning of the DIG4 display encoder/HDMI field definitions. The chunk ends in the middle of `DIG4_HDMI_ACR_PACKET_CONTROL`, after `HDMI_ACR_SEND_MASK`; the remaining masks for that register are outside this requested range.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` constants define bit offsets within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK` constants define the corresponding bit masks.
- Prefixes encode hardware instances: `DP3_` and `DIG3_` for DIO/DIG instance 3, and `DP4_` and `DIG4_` for instance 4.
- The numeric constants are compile-time data used by token-pasting register-list macros in the AMD DC driver.

Major visible register families:

- DP3 DPHY/link-layer fields: training pattern selection, 10-bit DPHY symbols, 8b/10b control, PRBS, scrambler control, DPHY CRC enable/control/result, MST CRC phase status, fast training control/status, FEC-related status bits, bypass controls, and HBR2 eye-pattern controls.
- DP3 secondary-data packet and MST transport fields: `DP_SEC_CNTL*`, framing registers, audio M/N and readback registers, timestamp, packet control, MSE rate control/update, stream allocation table registers and status mirrors, MSE link timing/misc, MSA timing parameters, MSO control, DSC enablement, GSP8-GSP11 controls, GSP enable double-buffer status, DB control, metadata transmission, ALPM and auxless ALPM controls.
- DIG3 frontend/output/HDMI/TMDS fields: source select, stereosync, bypass, split-link pixel grouping, Dolby Vision flags, output CRC, clock/test/random pattern generation, FIFO control/calibration, HDMI metadata/control/status/audio delay/ACR/VBI/infoframe/generic packet controls, HDMI GC, AFMT, backend enable, TMDS control characters, sync patterns, control-bit generation, DC balancer, version, and force-disable.
- DP4 DIO fields: link status, pixel format, colorimetry, lane configuration, stream enable/status, steer FIFO and TU overflow state, MSA misc, DPHY internal control, video timing M/N controls, link framing, DPHY control/training/CRC/fast training, secondary-data packet controls, MST stream allocation, MSO/DSC, GSP controls, DB control, metadata, ALPM, and auxless ALPM.
- DIG4 begins with the same frontend/output CRC/test/FIFO/HDMI metadata/control/status/audio/ACR pattern as DIG3, but this chunk stops before the full HDMI ACR mask set is visible.

Examples of field semantics visible in this chunk include enable bits (`DP_SEC_STREAM_ENABLE`, `DP_ALPM_ENABLE`, `DIG_FIFO_ENABLE`, `HDMI_DATA_SCRAMBLE_EN`), interrupt/status/acknowledge bits (`DP_FAST_TRAINING_COMPLETE_OCCURRED`, `DP_ALPM_WAKEUP_INTERRUPT_OCCURRED`, `HDMI_ERROR_ACK`), packed line/frame counters, packet line numbers, GSP send/pending/deadline flags, and CRC result fields.

## Control Flow

There is no direct runtime control flow. The macros influence driver behavior when included by DCN321 code that builds register shift and mask tables.

The consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes both `dcn_3_2_1_offset.h` and this `dcn_3_2_1_sh_mask.h`.
2. Resource code uses register-list macros such as `LINK_ENCODER_MASK_SH_LIST_DCN31(__SHIFT)`, `LINK_ENCODER_MASK_SH_LIST_DCN31(_MASK)`, `SE_COMMON_MASK_SH_LIST_DCN32(__SHIFT)`, and similar lists to initialize typed shift/mask structures.
3. Lower display code uses those structures with MMIO helper macros to update specific hardware fields, typically by combining a register address from the offset header with the shift/mask values from this header.
4. The actual control decisions are in Display Core stream encoder, link encoder, DIO, HDMI/DP, audio/packet, and resource-management code outside this generated header.

Because these definitions are data-only, a bad field position or mask does not create local control-flow changes; it causes later register updates to touch the wrong bits, which can alter DP link training, FEC, MST payload scheduling, infoframe transmission, HDMI scrambling/deep color, FIFO reset/calibration, ALPM wake/sleep behavior, or diagnostic CRC/test-pattern paths.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes.
- Its constants describe hardware state fields inside DCN 3.2.1 DIO/DIG registers.
- Consumer writes can affect physical/link state for DP3/DP4, including stream enablement, video timing, scrambler/FEC/training, secondary packet generation, MST allocation slots, MSO/DSC flags, ALPM timing, and auxless ALPM wake interrupts.
- Consumer writes can affect DIG3/DIG4 frontend and HDMI/TMDS state, including input selection, stereosync, Dolby Vision packet status, output CRC generation, test patterns, FIFO reset/threshold calibration, metadata packets, HDMI audio clock regeneration, infoframes, generic packets, guard-band/control characters, and TMDS DC balancing.
- Consumer reads use masks for status fields such as FEC active/ready, fast-training complete, CRC result-valid/result data, GSP send pending/deadline missed, FIFO reset/error/calibration, HDMI active AVMUTE and packet errors, and ALPM wake interrupt state.
- Instance numbering is part of the state contract: `DP3_`/`DIG3_` and `DP4_`/`DIG4_` macros are numerically similar but bind to different hardware blocks when paired with offset-header addresses.

## Dependencies

- Direct include dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes this header at line 83.
- Address dependency: the paired `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h` supplies register offsets and base indexes; this chunk supplies only field positions and masks.
- Register helper dependency: DC resource code includes `reg_helper.h` and uses macro-generated register tables where `__SHIFT` and `_MASK` suffixes are pasted into generated macro names.
- Functional consumers are indirect through DCN321 resource tables and shared DCN/DCE display code for stream encoders, link encoders, audio/AFMT, AUX/HPD, HDMI/DP packet programming, and DIO register access.
- The file depends on AMD's generated register naming convention. The comments such as `//DP4_DP_SEC_CNTL2` are not parsed C APIs, but they document the register group associated with the following macros.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any shift/mask mismatch can compile cleanly while programming the wrong hardware bit.
- Each field generally needs a consistent shift/mask pair. This chunk has two boundary exceptions: it begins with `DP3_DP_DPHY_CNTL` masks whose shifts are in the previous chunk, and it ends before most `DIG4_HDMI_ACR_PACKET_CONTROL` masks.
- Token-pasting consumers require exact macro spelling, including instance prefixes, double underscores before field names, and the `__SHIFT` or `_MASK` suffix forms.
- DP3 and DP4 blocks are highly repetitive. Copy/paste or regeneration drift between instances could be difficult to notice in review because most field layouts are intentionally identical.
- DIG3 and DIG4 HDMI/TMDS blocks are also repetitive. A wrong instance prefix can target the wrong display encoder while preserving apparently valid bit values.
- Some masks occupy high bits such as `0x80000000L` and many fields use packed 16-bit halves or 4-bit lanes. Consumers must use unsigned/register-width-safe update helpers; ad hoc signed arithmetic would be risky.
- Status, acknowledge, clear, pending, and mask bits are adjacent in several registers. Incorrect field selection can turn a status poll into an acknowledge/clear write or leave an interrupt masked.
- Generated comments are the only local grouping markers. Tools that reorder or deduplicate macros can break human auditability and token-pasting assumptions even if C preprocessing still succeeds.

## Unresolved Cross-Chunk References

- Lines before 32556 contain the start of the DP3 DIO block and the missing `DP3_DP_DPHY_CNTL__...__SHIFT` macros corresponding to the first masks in this chunk.
- Lines after 34953 contain the remaining `DIG4_HDMI_ACR_PACKET_CONTROL` masks and the rest of the DIG4 HDMI packet, infoframe, generic packet, TMDS, and closing header content.
- The offset/base-index definitions for all registers in this chunk are in `dcn_3_2_1_offset.h`, outside this chunk.
- The register-list macros that decide which of these fields are copied into typed DC structures are defined across DCN/DCE headers outside this chunk; this report only sees the constants and the direct include site.
- The authoritative hardware register database or generator that produced this header is not visible here, so field semantics beyond names, shifts, masks, and adjacent grouping remain inferred from the generated names.
