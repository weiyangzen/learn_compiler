# Chunk Research: chunk_ea02f5e9789f_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 37168-39597

## Scope

This chunk is a generated AMD DCN 2.1.0 register shift/mask header slice. It contains only preprocessor definitions for display encoder (`DIG*`) and DisplayPort (`DP*`) register bitfields. There are no functions, structs, enums, inline helpers, executable statements, or direct register offsets in this range.

The requested range starts inside `DIG1_AFMT_ISRC2_0`: the first visible line is the `AFMT_UPC_EAN_ISRC17` shift, while the matching `AFMT_UPC_EAN_ISRC16` shift is immediately before this chunk. The range ends inside `DP2_DP_SEC_FRAMING4`: it includes four shift definitions through `DP_SEC_AUDIO_MUTE`, while `DP_SEC_AUDIO_MUTE_STATUS` and all masks for that register follow after the chunk.

## APIs And Register Contracts

- The exported API is a set of macros using the generated forms `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The chunk contains 2,165 visible `#define` entries: 1,084 shift macros and 1,081 mask macros across 257 register-prefix groups. The shift/mask imbalance is caused by the line-range boundaries cutting into the opening and closing register blocks.
- The visible `DIG1` portion covers AFMT ISRC continuation, HDMI generic packet line controls, HDMI double-buffer control, Display Metadata Engine control, MPEG and generic infoframe bytes, HDMI ACR fields, audio info fields, IEC 60958 channel-status fields, audio CRC/ramp/status controls, AFMT packet/infoframe/audio-source controls, backend enable/control fields, TMDS control/pattern/DC-balance fields, lane enable, AFMT VBI packet-control slot programming, and force-disable.
- The `DP1` block begins at the `dce_dc_dio_dp1_dispdec` address-block marker and covers DisplayPort link control, pixel format, MSA colorimetry/misc/timing/VBID fields, stream timing, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training fields, secondary-data packet controls, audio M/N and timestamp fields, MST/MSE slot allocation and status fields, MSO controls, DSC controls, DP secondary generic packet controls, metadata transmission, bytes-per-pixel, and ALPM controls.
- The `DIG2` block begins at the `dce_dc_dio_dig2_dispdec` address-block marker and repeats the encoder-side contract for the second DIG instance, including frontend control, output CRC, clock/test/random pattern generation, FIFO status, HDMI control/status/packet/control blocks, AFMT audio/ISRC/infoframe/channel-status controls, TMDS controls, backend controls, lane enable, VBI packet-control slots, and force-disable.
- The `DP2` block begins at the `dce_dc_dio_dp2_dispdec` address-block marker and covers the first part of the second DisplayPort instance: link/video/MSA controls, DPHY training and CRC blocks, fast training, and secondary-data control/framing fields through the partial `DP2_DP_SEC_FRAMING4` register.

These macros are field-level hardware contracts. Code that includes this header combines each mask and shift with a register value to extract a bitfield or to encode a field before writing an MMIO register through AMD display register-access helpers.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and generator-driven:

- Comment lines identify register names and address-block transitions.
- Each register group lists shift constants and matching mask constants.
- DIG and DP instances repeat the same layout pattern with instance-specific prefixes such as `DIG1_`, `DP1_`, `DIG2_`, and `DP2_`.

Runtime sequencing is supplied by display driver code outside this file. That code decides when to configure HDMI/AFMT/TMDS/DP/DSC/MST state, when to poll status bits, and when to write clear or ack fields such as double-buffer-taken clears, CRC acknowledgements, fast-training acknowledgements, and secondary-data collision acknowledgements.

## State And Data Effects

- The chunk defines preprocessor constants only. It allocates no storage, initializes no objects, and mutates no state by itself.
- The constants indirectly affect display hardware state when included code uses them for register reads, writes, read-modify-write operations, polling, or status acknowledgement.
- The visible field families govern HDMI packet scheduling and audio clock regeneration, AFMT infoframe/audio/channel-status packet contents, metadata double buffering, TMDS character generation and DC balancing, DIG backend/lane enablement, DisplayPort link/video stream setup, DP PHY training/test/CRC features, DP secondary-data packet transmission, MST/MSE allocation, DSC controls, and ALPM behavior.
- Several fields represent hardware status or handshake state rather than ordinary configuration, including pending/taken/taken-clear bits, FIFO underflow/overflow indicators, CRC result-valid bits, fast-training completion bits, MSE update/status bits, and secondary-data send/deadline/collision status.

## Dependencies

- The chunk depends on the file-level include guard and generated header context defined before line 37168.
- It must be used with companion DCN 2.1.0 register offset/base-index definitions, especially `dcn_2_1_0_offset.h`, because this file supplies bit positions but not MMIO addresses.
- Consumers depend on AMD display register helper macros and generated register tables that pair offset macros with these shift/mask macros. The C preprocessor does not enforce that a `DIG2_*` mask is used only with the matching `DIG2_*` register offset.
- The numeric masks use 32-bit register layouts and an `L` suffix. Callers should keep values in unsigned register-sized types or existing helper APIs, especially for high-bit masks such as `0x80000000L`, `0xC0000000L`, and `0xFFFF0000L`.
- Hardware semantics, reset values, read/write permissions, and side effects are not encoded here. They come from the DCN 2.1 display hardware specification and the surrounding AMDGPU/DC driver logic.

## Risks And Edge Cases

- Boundary risk: this chunk is not self-contained. It starts after one `DIG1_AFMT_ISRC2_0` shift definition and ends before one `DP2_DP_SEC_FRAMING4` shift plus all five visible masks for that register.
- Generated-header drift is high impact. A wrong shift or mask compiles cleanly but can program the wrong display hardware bits, causing HDMI/DP link failures, incorrect packet contents, audio problems, or broken status polling.
- Repeated DIG/DP instance blocks are easy to confuse during manual review. A prefix typo or stale generated copy can silently bind a field layout to the wrong encoder or DP instance.
- The header exposes no type safety or field-width validation. Callers can pass out-of-range values, combine unrelated masks, or use a mask with the wrong register unless higher-level helpers or generated tables prevent it.
- Some fields are command/status handshakes with clear or ack semantics. Incorrect reuse as plain configuration bits can drop events, leave pending state uncleared, or acknowledge hardware conditions unintentionally.
- The macro names are long and similar across HDMI generic packets, AFMT generic bytes, DP GSP controls, MSE slots, and TMDS control patterns. Automated tooling should parse full names rather than relying on short suffix matching.

## Unresolved Cross-Chunk References

- The preceding chunk contains the missing `DIG1_AFMT_ISRC2_0__AFMT_UPC_EAN_ISRC16__SHIFT` line and earlier `DIG1` AFMT ISRC1/ISRC2 context.
- The following chunk contains the rest of `DP2_DP_SEC_FRAMING4`, starting with `DP_SEC_AUDIO_MUTE_STATUS`, and then continues the remaining `DP2` secondary-data, MST/MSE, DSC, metadata, and later register groups if present.
- Register offsets, base indices, and address-block base definitions are outside this chunk, so this report cannot verify that every visible mask/shift pair is paired with the correct MMIO address macro.
- Runtime users are outside this header. This chunk alone cannot determine which fields are actively programmed by DCN 2.1 driver paths and which are generated for completeness but unused in the current source tree.
- Whole-file synthesis should reconcile the repeated `DIG1`/`DIG2` and `DP1`/`DP2` layouts with adjacent chunks to confirm complete field coverage and identify any intentional instance-specific differences.
