# Chunk Research: chunk_dc22d6c7eacf_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 42147-44570

## Scope

This chunk is a middle slice of the generated DCN 2.0.0 ASIC register shift/mask header. It contains preprocessor constants for display output blocks, not executable C. The requested range starts inside the `DP1_DP_MSA_TIMING_PARAM3` register field definitions and ends inside the `DIG3_TMDS_STEREOSYNC_CTL_SEL` register field definitions.

The visible content is organized as comment-delimited register groups followed by paired `__SHIFT` and `_MASK` macros for each bitfield. Within this range there are 2,167 visible `#define` lines: 1,083 shift definitions and 1,084 mask definitions. The one-extra mask count is caused by the chunk starting after the shift definitions for `DP1_DP_MSA_TIMING_PARAM3`.

## APIs And Data Defined

The chunk exports C preprocessor macros consumed by AMD display driver code and by generated register tables. Each macro name follows the hardware pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field lsb position.
- `<REGISTER>__<FIELD>_MASK` gives the field bit mask, usually with an `L` suffix.

The first visible section completes `DP1` DisplayPort main-stream attributes and secondary packet controls:

- `DP1_DP_MSA_TIMING_PARAM3` tail masks for horizontal sync width and polarity.
- `DP1_DP_MSA_TIMING_PARAM4` display stream height/width fields.
- `DP1_DP_MSO_CNTL`, `DP1_DP_MSO_CNTL1`, and `DP1_DP_DSC_CNTL` for multi-stream output and Display Stream Compression fields.
- `DP1_DP_SEC_CNTL2` through `DP1_DP_SEC_CNTL7` for generic secondary packet send, pending, deadline, line number, active, and idle-send controls.
- `DP1_DP_DB_CNTL`, `DP1_DP_MSA_VBID_MISC`, `DP1_DP_SEC_METADATA_TRANSMISSION`, `DP1_DP_DSC_BYTES_PER_PIXEL`, and `DP1_DP_ALPM_CNTL`.

The chunk then covers the `dce_dc_dio_dig2_dispdec` address block. `DIG2_*` groups define digital frontend/backend, HDMI packet/audio, AFMT audio metadata, CRC, generic infoframe, TMDS, and force-disable fields. Examples include `DIG2_DIG_FE_CNTL`, `DIG2_HDMI_CONTROL`, `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, `DIG2_AFMT_60958_*`, `DIG2_AFMT_AUDIO_PACKET_CONTROL`, `DIG2_DIG_BE_CNTL`, and `DIG2_TMDS_*`.

The middle of the chunk covers the `dce_dc_dio_dp2_dispdec` address block. `DP2_*` groups define DisplayPort link status, pixel format, MSA colorimetry, video timing, DPHY training/CRC/scrambling, secondary packet/audio timestamp controls, MST/MSE slot allocation timing and status, MSO/DSC, metadata, double-buffer, VBID, and ALPM fields.

The final visible section starts the `dce_dc_dio_dig3_dispdec` address block. It mirrors much of the `DIG2_*` HDMI/AFMT/TMDS surface for digital encoder instance 3 and continues through `DIG3_TMDS_STEREOSYNC_CTL_SEL__TMDS_STEREOSYNC_CTL_SEL__SHIFT`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants. Runtime behavior enters them indirectly when AMDGPU DCN display code expands register-access helper macros or table initializers that combine register addresses from sibling headers with these shift/mask names.

The implicit flow for consumers is:

1. Select a hardware block instance, such as DP1, DP2, DIG2, or DIG3.
2. Select a register field macro pair from this header.
3. Use the mask and shift to compose a register write, extract a register read value, or populate a register-field descriptor table.
4. Program display link state, HDMI/audio packets, DisplayPort secondary data, DSC/MSO/MST state, TMDS controls, or status/CRC acknowledgement bits.

The chunk itself performs no branching, no I/O, no register access, and no validation.

## State And Data Effects

The macros have no storage and mutate no state by themselves. Their effect is entirely through consuming code that uses them to access memory-mapped display registers.

If used correctly, the constants describe hardware bit layouts for:

- DisplayPort stream timing, VBID, secondary packet transmission, DSC, ALPM, MSO, and double-buffer control.
- HDMI metadata/generic/audio packets, audio clock regeneration, infoframes, GCP, VBI packet handling, and packet update/status bits.
- AFMT audio infoframe fields, IEC 60958 channel-status fields, audio CRC/ramp test controls, audio source selection, and FIFO/status acknowledgements.
- Digital encoder frontend/backend routing, enable state, CRC/status, FIFO state, TMDS control characters, and TMDS feedback/stereosync selection.

Incorrect values would not fail locally in this header; they would produce wrong register writes or reads at runtime, potentially affecting link bring-up, audio packetization, metadata delivery, DisplayPort MST/MSO behavior, DSC setup, or status-bit acknowledgement.

## Dependencies

This chunk depends on the broader generated header context:

- The include guard, file-level generation provenance, and sibling register address macros are outside this chunk.
- Consumers normally pair these `_sh_mask.h` definitions with corresponding register-offset headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/`.
- Higher-level AMD display code typically accesses these macros through generated register lists and helpers rather than calling anything in this chunk directly.
- The `DP1`, `DP2`, `DIG2`, and `DIG3` macro families are repeated across adjacent ASIC-generation headers, so cross-generation code may rely on consistent names while values vary by hardware generation.

No local type, function, enum, or struct definition is introduced here. The only language dependency is the C preprocessor.

## Risks And Invariants

- The chunk is not syntactically self-contained. It starts with masks whose `__SHIFT` companions and register comment are immediately before the requested line range, and it ends before the final mask for `DIG3_TMDS_STEREOSYNC_CTL_SEL`.
- Macro names are part of a generated hardware contract. Renaming a macro can break generated register tables or driver source that expects exact field names.
- Bitfield mask/shift consistency is the main invariant. A field's mask must align with its shift and width; the header does not enforce this with compile-time checks.
- Many control/status fields are single-bit acknowledgements or pending flags. A wrong mask can acknowledge the wrong condition or miss a required hardware status transition.
- Repeated instance blocks such as `DIG2`/`DIG3` and `DP1`/`DP2` look intentionally similar. Mechanical edits risk copying an instance number or field width incorrectly.
- The constants are hardware-specific. Reusing values across DCN generations without checking the corresponding ASIC register specification could silently misprogram hardware.
- Formatting tools should preserve macro spelling, hexadecimal values, and integer suffixes because downstream code may include these headers in low-level register programming paths.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `DP1_DP_MSA_TIMING_PARAM3` register comment and its `VSYNCWIDTH`, `VSYNCPOLARITY`, `HSYNCWIDTH`, and `HSYNCPOLARITY` shift definitions.
- Line 44571, just after the requested range, contains `DIG3_TMDS_STEREOSYNC_CTL_SEL__TMDS_STEREOSYNC_CTL_SEL_MASK`; the next chunk also continues the `DIG3_TMDS_*` field family.
- The corresponding register address definitions for these fields are outside this `_sh_mask.h` chunk and must be resolved in sibling generated headers.
- The consuming AMDGPU display code that maps these macros into register read/write helpers is outside this chunk.
- The generator or authoritative hardware register database that produced these definitions is not visible here, so mask/shift correctness cannot be independently derived from this range alone.
