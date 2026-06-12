# Chunk Research: chunk_a3e0b94085d8_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 34978-37387

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 shift/mask header. It defines C preprocessor constants for bitfield shifts and masks in AMD display output blocks. The range is data-only: there are no functions, structs, enums, inline helpers, branches, loops, or runtime statements.

The chunk begins inside `DIG0_HDMI_GENERIC_PACKET_CONTROL5`, after the corresponding `__SHIFT` constants and the first generic packet mask pairs were already defined in the previous chunk. It then covers the end of the DIG0 HDMI generic packet controls, DIG0 HDMI/AFMT/DIG backend/TMDS fields, a complete `DP1` DisplayPort register-field span, the opening DIG1 frontend/HDMI/TMDS span, and most of the `DP2` DisplayPort span. The requested range ends immediately after two `DP2_DP_DB_CNTL` shift macros, before the rest of that register's shifts and masks.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,168 visible `#define` lines.
- Shift constants encode the bit offset of a field inside a 32-bit register, for example `DP1_DP_LINK_CNTL__DP_LINK_TRAINING_COMPLETE__SHIFT`.
- Mask constants encode the field's bit mask, for example `DP1_DP_LINK_CNTL__DP_LINK_TRAINING_COMPLETE_MASK`.
- Consumers combine a shift and mask with register offsets from the matching `*_offset.h` headers and MMIO helpers to read, write, or update hardware fields.

Major visible register families include:

- DIG0 HDMI generic packet, guard-band, ACR, double-buffer, backend enable, audio formatter, and TMDS fields.
- DIG0 TMDS control-character, sync-character, DC-balancer, and control-bit generator fields.
- DP1 link, pixel format, MSA, video stream, DPHY, training, CRC, secondary packet, MST/MSE/MSO, DSC, ALPM, GSP8-GSP11, metadata, and double-buffer fields.
- DIG1 frontend, output CRC, test/random pattern, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet fields, backend enable, audio formatter, and TMDS fields.
- DP2 link, pixel format, MSA, video stream, DPHY, training, CRC, secondary packet, MST/MSE/MSO, DSC, and the beginning of double-buffer fields.

The `DP1` and `DP2` groups are largely repeated instance-specific APIs. Their field names and masks are intentionally parallel so shared DisplayPort code can use instance-specific register lists while preserving common field semantics.

## Control Flow

There is no runtime control flow in this chunk. The generated macros affect control flow only indirectly through register programming code that includes this header.

Typical consumer flow:

1. A DCN 3.1.6 display source includes this shift/mask header and a matching register-offset header.
2. Register-table macros select an instance-specific register name such as `DP1_DP_SEC_CNTL` or `DIG1_HDMI_CONTROL`.
3. Field-update helpers use token-pasted `__SHIFT` and `_MASK` constants to pack or extract the desired field value.
4. MMIO read/write helpers apply the updated register value to display hardware.

Incorrect constants in this chunk can redirect later field updates to the wrong bit positions. That can alter HDMI packet scheduling, audio clock recovery, DisplayPort link training, secondary-data-packet transmission, MST slot allocation, DSC setup, or double-buffer handoff behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants describe mutable hardware state owned by DIG, HDMI, TMDS, AFMT, and DisplayPort encoder blocks.
- HDMI-related state includes generic packet immediate-send bits, line scheduling, enable double-buffer pending bits, AVMUTE/default phase/packing phase fields, audio clock recovery `CTS`/`N` values, and HDMI DB pending/taken/lock/disable flags.
- TMDS-related state includes sync/control character patterns, DC-balancer settings, feedback delay/select fields, stereo sync selection, and generated control-bit timing.
- DP link and PHY state includes link training completion/patterns, lane and enhanced-frame controls, pixel encoding, colorimetry, DPHY lane symbols, 8b/10b, PRBS, scrambling, CRC enable/results, and fast-training fields.
- DP stream and packet state includes video timing, M/N values, VBID/MSA fields, secondary packet enable/send/pending/deadline flags, audio M/N values, timestamps, metadata, and GSP packet controls.
- MST/MSO/MSE state includes stream allocation-table entries, rate controls, timing, status readbacks, number of SST links, and per-secondary-packet enable fields.
- DB control state includes register double-buffer pending/taken/clear/lock/disable and vertical-update DB fields where complete definitions are visible.

## Dependencies

- This file depends on generated AMD ASIC register naming conventions. The `DIG0`, `DIG1`, `DP1`, and `DP2` prefixes are part of the macro API used by token-pasting register-table code.
- The matching offset header for this ASIC supplies register addresses; this chunk supplies only field positions and masks.
- Consumer code must use AMD display MMIO helpers and generated register lists to combine offsets, masks, shifts, and base addresses.
- Numeric field semantics are defined externally by the DCN 3.1.6 hardware register specification or generator input; this chunk only exposes the generated C constants.
- Adjacent instance blocks matter for validation: `DP1` and `DP2` should remain structurally aligned, and `DIG0`/`DIG1` HDMI/TMDS sections use repeated field layouts with instance-specific prefixes.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A single incorrect mask or shift can compile cleanly while causing MMIO updates to touch the wrong hardware field.
- Macro names are API contracts. Renaming, reordering suffixes, or changing instance prefixes can break token-pasting consumers even when values are unchanged.
- Many fields are paired as `__SHIFT` plus `_MASK`; checks must account for this requested chunk beginning and ending in the middle of register definitions.
- Wide fields must preserve their mask width, especially 16-bit line-number fields, 20-bit ACR fields, 13-bit DSC slice width fields, and packed MST/MSO nibble fields.
- Repeated DP1/DP2 blocks are expected but risky: copy/paste or generation errors may leave one instance with a mismatched field, mask, or prefix.
- Pending/taken/clear fields often have hardware side effects when written by consumers. The header does not encode read-only, write-one-to-clear, or timing semantics, so generated constants alone are insufficient for safe behavioral changes.
- Long hexadecimal constants carry an `L` suffix. Removing suffixes or changing literal formatting could affect compiler interpretation on some build paths, even though these are intended as 32-bit field masks.

## Unresolved Cross-Chunk References

- Lines before 34978 contain the `//DIG0_HDMI_GENERIC_PACKET_CONTROL5` section header, all `DIG0_HDMI_GENERIC_PACKET_CONTROL5__...__SHIFT` definitions, and mask definitions for generic packets 0-4. This chunk only contains masks for generic packets 5-14.
- Lines after 37387 contain the rest of `DP2_DP_DB_CNTL`: `DP_DB_TAKEN_CLR`, `DP_DB_LOCK`, `DP_DB_DISABLE`, `DP_VUPDATE_DB_*` shifts, and all masks for that register.
- The remainder of the DP2 block after `DP2_DP_DB_CNTL` is outside this chunk, including later VBID metadata and GSP/ALPM fields that likely mirror the later DP1 definitions.
- Register offsets, base indices, access helper macros, and actual call sites are outside this chunk, so absolute MMIO addresses and runtime programming order cannot be resolved here.
- The generator source or hardware register database is not visible in this line range; authoritative explanations for reserved gaps, field widths, and side-effect semantics remain external.
