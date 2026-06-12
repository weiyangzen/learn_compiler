# Chunk Research: chunk_fa149f329dd3_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 32594-34999

## Scope

This chunk is a generated AMD DCN 3.6.0 register shift/mask header slice. It contains C preprocessor constants for DIG/HDMI/TMDS/DP bitfields, not executable driver logic.

The range starts at the last mask macro for `DIG0_DIG_OUTPUT_CRC_CNTL`, then completes most of the `DIG0` HDMI/TMDS backend field definitions, covers the full visible `DP1` DisplayPort field block, covers most of `DIG1`, and begins the `DP2` DisplayPort block through the first two `DP2_DP_DPHY_FAST_TRAINING_STATUS` shift definitions. The chunk is not a standalone syntactic or semantic unit because both boundaries split register groups.

## APIs And Data Defined

- Public API surface is 2,169 `#define` macros using the generated form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible macros consist of 1,085 shift definitions and 1,084 mask definitions. The one-count mismatch is caused by the chunk ending before the `DP2_DP_DPHY_FAST_TRAINING_STATUS` mask macros.
- Register comments identify 231 register groups or address-block markers in this range.
- `DIG0_*` fields describe digital output front/back-end, HDMI, AFMT audio clock, TMDS, FIFO, CRC, test pattern, generic packet, ACR, DB, and metadata controls. This chunk starts after the `DIG0_DIG_OUTPUT_CRC_CNTL` shift and earlier mask fields, so that first group is only partially visible.
- `DP1_*` fields cover a full DisplayPort instance for link status/configuration, pixel format, MSA timing and colorimetry, video stream enable/status, steer FIFO, DPHY training/scrambler/CRC/PRBS/8b10b/FEC/fast-training controls, secondary-data packet controls, MSE/MST slot-allocation tables, MSO controls, DSC mode, metadata transmission, ALPM/auxless ALPM controls, GSP8-GSP11 controls, DB state, and stream/link symbol counters.
- `DIG1_*` mirrors the visible `DIG0` family for digital output instance 1, including FE/BE clock and enable controls, output CRC, test pattern, FIFO, HDMI packet and metadata controls, ACR, AFMT, TMDS sync/control/data-balance generation, and a `DIG1_DIG_VERSION` field. `DIG1_DIG_DEBUG` appears only as a comment with no visible field macros in this chunk.
- `DP2_*` begins the DisplayPort instance 2 block and mirrors the early `DP1` DPHY/link/video fields through `DP2_DP_DPHY_FAST_TRAINING_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time register metadata used by AMD display code when building MMIO read/write/update operations.

The typical consuming flow is:

1. DCN 3.6 code includes `dcn_3_6_0_offset.h` for register offsets and this header for field shifts/masks.
2. Register table macros or field update helpers token-paste register and field names to obtain the matching `__SHIFT` and `_MASK` constants.
3. Callers use those constants to pack, mask, read, or update hardware register fields through display MMIO helpers.

This chunk affects runtime behavior indirectly. Incorrect field positions or masks can cause consumers to enable the wrong HDMI packet bit, misprogram DP link training/FEC/scrambling, acknowledge the wrong interrupt/status bit, set the wrong line number, or corrupt MST/MSO/GSP/ALPM configuration.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- It defines compile-time hardware state layout for DCN 3.6.0 DIO display output blocks.
- State affected by consumers includes HDMI metadata and generic packet scheduling, audio clock regeneration values, AVMUTE/general-control packet state, double-buffer pending/taken bits, TMDS control character/test pattern/DC-balance state, DIG FE/BE clock and enable state, DP video-stream enable/status, DP DPHY training/FEC/scrambler/CRC/PRBS state, DP secondary packet/GSP state, MST slot allocation, MSO secondary stream packet enables, DSC mode, DP metadata packets, ALPM low-power transitions, and stream/link symbol counters.
- The repeated `DIG0`/`DIG1` and `DP1`/`DP2` patterns are instance-specific compile-time data; identical field names and masks across instances are expected, but the prefix selects which hardware instance a consumer targets.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` include this DCN 3.6.0 mask header together with `dcn_3_6_0_offset.h`.
- The matching offset header supplies `mm...` register addresses. This chunk supplies only field masks and shifts.
- Consumers depend on AMD display register helper macros that combine offsets, masks, and shifts for read/modify/write operations. The helper definitions and the code paths choosing field values are outside this chunk.
- Semantics are tied to the generated ASIC register database for DCN 3.6.0. Neighbor ASIC headers contain similar names but are not interchangeable contracts.

## Risks And Invariants

- Exact generated values are the core invariant. A one-bit shift or mask error can compile cleanly while programming an unrelated hardware field.
- Shift/mask pairs must stay aligned. Most fields in this chunk appear as a `__SHIFT` macro followed by a corresponding `_MASK` macro; split chunk boundaries create apparent mismatches that are not necessarily real file-level defects.
- Token-pasted macro names are API. Renaming a register prefix, field token, `__SHIFT` suffix, or `_MASK` suffix can break consumers even when numeric values are unchanged.
- Repeated instance blocks must remain instance-consistent. Copying `DIG0` values into `DIG1` with the wrong prefix, or mixing `DP1` and `DP2` names, would direct updates to the wrong register instance.
- Some field names include `MASK` as part of the hardware field, producing macro names such as `..._MASK_MASK`. These are intentional generated names and should not be normalized away.
- Status/ack/pending bits in DP, HDMI DB, GSP, ALPM, and CRC groups are easy to confuse because adjacent bits often mean different actions. Consumers may rely on write-one-clear or hardware-latched semantics not visible in this header.
- This is generated header data. Manual edits risk divergence from the ASIC source database and from related offset headers.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the beginning of `DIG0_DIG_OUTPUT_CRC_CNTL`, including `DIG_OUTPUT_CRC_EN`, `DIG_OUTPUT_CRC_LINK_SEL`, and `DIG_OUTPUT_CRC_DATA_SEL` shifts plus the first two masks. This chunk only includes `DIG_OUTPUT_CRC_DATA_SEL_MASK`.
- Lines after this chunk complete `DP2_DP_DPHY_FAST_TRAINING_STATUS` with `COMPLETE_MASK` and `COMPLETE_ACK` shifts and all status masks, then continue the remaining `DP2` secondary-data, MSE/MSO, metadata, ALPM, GSP, and counter groups.
- Offset definitions for all visible registers are in `dcn_3_6_0_offset.h`, outside this chunk.
- The code that assigns values to these fields and sequences programming of HDMI, TMDS, DP link training, MST/MSO, DSC, metadata, and ALPM is outside this generated header.
- The ASIC register generator and source database are not visible here, so the authoritative reason for gaps such as the comment-only `DIG1_DIG_DEBUG` marker cannot be determined from this chunk alone.
