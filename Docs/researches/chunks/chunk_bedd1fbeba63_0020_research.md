# Chunk Research: chunk_bedd1fbeba63_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 42099-44316

## Scope

This chunk is a generated DCN 3.5.1 register shift/mask header slice. It is data-only C preprocessor content: 2,218 visible `#define` lines, with no functions, structs, enums, inline helpers, includes, or executable statements. The visible definitions describe bit positions and masks for DP symbol encoder instance 3 (`DP_SYM32_ENC3`), MPCC blender instances 0-3 (`MPCC0` through `MPCC3`), and MPCC output gamma/gamut blocks (`MPCC_OGAM0` through part of `MPCC_OGAM3`).

The chunk starts mid-register-family at `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL8` and ends inside the `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33` field set. It contains 1,110 `__SHIFT` macros and 1,108 `_MASK` macros; the mismatch is caused by chunk boundaries, not by an obvious local pattern break.

## APIs And Data Defined

- The exported API is a collection of preprocessor constants named `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. Consumers use these with register read/modify/write helpers to pack and extract hardware bitfields.
- Lines 42099-42252 continue DP secondary data packet generic-stream packet controls for `GSP_CONTROL8` through `GSP_CONTROL14`. Each visible control register repeats fields for video/idle continuous transmission, one-shot triggering and position, double buffering, payload size, SOF reference, deadline-missed/pending status, double-buffer pending status, and a 16-bit transmission line number in bits 31:16.
- Lines 42253-42336 define the remaining visible `DP_SYM32_ENC3` SDP/video/audio/memory fields: stream enable and CRC controls, audio packet enable/mute and concatenation count fields, metadata packet double-buffering and line number, MSA and VBID timing controls, video stream enable/status, panel replay tunneling optimization, CRC result/status fields, memory power control, and a full-width spare register mask.
- Lines 42337-42600 define MPCC blend-plane fields for instances `MPCC0` through `MPCC3`. Each instance has top/bottom source selectors, OPP ID, blend control, stereo/multi-plane control, update-lock selection and status, top/bottom gain values, background RGB/YCbCr component fields, OGAM memory power controls, and idle/busy/disabled status bits.
- Lines 42601-43054 cover `MPCC_OGAM0`, including OGAM mode/select/current status, LUT index/data/control fields, RAMA and RAMB region start/slope/base/end/offset fields for RGB channels, region-pair LUT offset/segment-count fields for regions 0-33, gamut remap format/mode, and two banks of gamut remap matrix coefficients.
- Lines 43055-43486 repeat the same MPCC OGAM field layout for `MPCC_OGAM1`.
- Lines 43487-43932 repeat the same layout for `MPCC_OGAM2`.
- Lines 43933-44316 start `MPCC_OGAM3`, covering OGAM control, LUT control, complete RAMA region programming, and RAMB programming through the first two fields of `RAMB_REGION_32_33`.

## Control Flow

There is no runtime control flow in the chunk. The effective control flow is in downstream AMD display code that includes this header together with the matching register-offset header and uses macro names to build MMIO updates.

Typical use is compile-time token selection: a register-table macro names a register and field, the C preprocessor expands the matching `__SHIFT` and `_MASK` constants, and helper code shifts, masks, writes, or reads the field value. Incorrect values here can alter downstream control decisions indirectly, for example by reading the wrong MPCC busy/status bit, polling a stale double-buffer pending bit, or programming a line-number field into the wrong register bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- For DP_SYM32_ENC3, consumer writes affect secondary data packet transmission state, audio infoframe generation, metadata packet timing, MSA/VBID timing, video stream enable/disable behavior, CRC capture, and encoder memory power policy.
- For MPCC0-3, consumer writes affect plane composition routing, alpha blending mode, global alpha/gain, stereo or frame/field alternation controls, update-lock coordination, background color values, OGAM memory power state, and status polling.
- For MPCC_OGAM0-3, consumer writes affect output gamma LUT selection and load control, piecewise-linear RAMA/RAMB region segmentation for red/green/blue channels, per-channel offsets/slopes/bases/endpoints, and gamut remap coefficient banks.
- Current/status fields such as `MPCC_OGAM_MODE_CURRENT`, `MPCC_OGAM_SELECT_CURRENT`, `MPCC_UPDATE_LOCKED_STATUS`, `MPCC_IDLE`, `MPCC_BUSY`, `AUDIO_MUTE_STATUS`, and DP GSP pending/deadline fields are read-side state views whose mask/shift values must match hardware encoding exactly.

## Dependencies

- This header depends on the rest of `dcn_3_5_1_sh_mask.h` for the complete generated macro set, include guard, neighboring register families, and the missing boundary definitions outside this chunk.
- Consumers need the matching DCN 3.5.1 register-offset header, usually `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`, to map these field definitions to MMIO addresses.
- AMD display register helpers and table macros typically depend on exact token-pasting conventions: register prefix, field name, `__SHIFT`, and `_MASK` suffixes are part of the API.
- Hardware semantics come from DCN 3.5.1 display blocks: DP SYM32 encoder instance 3, MPC/MPCC compositor instances, MPCC output gamma RAMs, and gamut remap hardware. This chunk only records numeric encodings, not validation rules or programming order.
- Related consumer code is outside the chunk, likely under AMD display DCN resource, link encoder/DP, MPC/MPCC, and color/gamma programming paths.

## Risks And Invariants

- Generated-register fidelity is the main invariant. Any changed shift or mask can compile cleanly while programming the wrong hardware bits.
- Shift/mask pairs must remain aligned. For example, single-bit DP GSP enable and pending fields use masks from `0x00000001L` through `0x00000400L`, while `GSP_TRANSMISSION_LINE_NUMBER` uses `0xFFFF0000L` with shift `0x10`.
- The repeated MPCC instance blocks are intentionally similar. Copy/paste or regeneration errors that leave an `MPCC1` macro under an `MPCC2` section, or duplicate a field with the wrong instance prefix, would break token-based consumers even if the numeric value looked plausible.
- OGAM RAM region definitions are dense and repetitive. Region pair registers consistently use low-region LUT offset at bits 8:0, low-region segment count at bits 14:12, high-region LUT offset at bits 24:16, and high-region segment count at bits 30:28. Boundary or off-by-one errors in region numbers would be hard to detect by compilation alone.
- RGB channel suffixes (`_R`, `_G`, `_B`) are semantic. Swapping masks or fields between channels would produce color errors rather than a type or syntax failure.
- Status fields and writable controls share the same macro namespace style. Consumer code must know from hardware documentation whether a field is writable, read-only, current-state, or pending-state; the header itself does not encode access permissions.
- Some masks intentionally cover multi-bit numeric ranges, not booleans. Consumers must range-check values before shifting because these macros do not prevent truncation.

## Unresolved Cross-Chunk References

- Lines before 42099 contain the earlier `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` macros and likely `GSP_CONTROL0` through `GSP_CONTROL7`; this chunk only sees controls 8-14.
- The chunk ends after `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33__MPCC_OGAM_RAMB_EXP_REGION32_NUM_SEGMENTS__SHIFT`. The matching region 33 shift definitions and the `_MASK` definitions for region 32/33 are on following lines outside this requested range.
- Later lines after 44316 continue `MPCC_OGAM3` with remaining RAMB region masks, gamut remap mode/format, coefficient fields, and any subsequent register families.
- Earlier chunks are needed to verify whether `MPCC_OGAM0`, `MPCC_OGAM1`, and `MPCC_OGAM2` start cleanly or whether any preceding macros belong to their offset/address groups.
- The matching offset file and the C consumers are required to determine which of these macros are actually referenced by current build configurations and which are generated but unused.
