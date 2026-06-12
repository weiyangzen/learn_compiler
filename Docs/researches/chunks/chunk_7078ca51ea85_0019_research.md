# Chunk Research: chunk_7078ca51ea85_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 44692-47089

## Scope

This chunk is a generated DCN 3.2.0 register shift/mask header slice for HPO DisplayPort stream encoder, audio packet generator, dynamic metadata engine, video packet generator, and DP SYM32 encoder instances. It is data-only C preprocessor content: no functions, structs, enums, storage definitions, or executable statements are present.

The range starts inside the `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` field list, after that register's shift definitions and early masks. It then covers the remainder of DP SYM32 encoder 0's SDP/audio/video/CRC/memory fields, complete HPO stream encoder 1 and 2 related blocks, and the start of HPO stream encoder 3. It ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL8`, after only the first three shift macros for that register.

## APIs And Data Defined

- The public surface is 2,140 `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.
- Visible macro counts are 1,069 shift macros and 1,071 mask macros. The mismatch is caused by chunk boundaries: line 44692 begins with five trailing masks for encoder 0 `GSP_CONTROL14`, while line 47089 ends with three leading shifts for encoder 3 `GSP_CONTROL8`.
- Shift values are bit positions encoded as small hex constants, for example `0x0`, `0x4`, `0x8`, `0x10`, and `0x1f`.
- Mask values are 32-bit field masks with an `L` suffix, including single-bit controls, byte lanes, 16-bit fields, and full-register masks such as `0xFFFFFFFFL`.

Major visible register families:

- Tail of `DP_SYM32_ENC0`: SDP stream/audio controls, metadata packet control, MSA/VBID/stream controls, panel replay tunneling, video CRC control/results/status, memory power control, and spare fields.
- `DP_STREAM_ENC1`, `DP_STREAM_ENC2`, and `DP_STREAM_ENC3`: clock enable/status bits, pixel and audio stream source mux selectors, clock-ramp FIFO controls/status, FIFO level calibration fields, and spare fields.
- `APG1`, `APG2`, and `APG3`: reset and enable fields, DP audio stream ID, ASP channel-count override, debug audio generation, packet source selection, audio CRC control/result fields, audio/HBR/FIFO status, output-active status, memory power fields, and spare fields.
- `DME7`, `DME8`, and `DME9`: metadata HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable flags, missed-transmission status/clear fields, and DME memory power fields.
- `VPG7`, `VPG8`, and `VPG9`: indexed generic packet access/data bytes, generic packet frame-update and immediate-update bits for generic packets 0-14 plus pending bits, generic lock/conflict status, VPG memory power, ISRC data access/data bytes, and MPEG info fields.
- Full `DP_SYM32_ENC1` and `DP_SYM32_ENC2` field sets: enable/reset/status, pixel-to-symbol FIFO controls, MSA and pixel-format double-buffer controls, pixel encoding/component-depth fields, MSA payload registers 0-8, HBLANK width, generic SDP packet controls 0-14, SDP/audio/metadata controls, video stream and VBID controls, panel replay, CRC, memory power, and spare fields.
- Beginning of `DP_SYM32_ENC3`: enable/reset/status, video FIFO, MSA and pixel-format controls, MSA payload registers 0-8, HBLANK width, complete generic SDP packet controls 0-7, and the first three shifts for generic SDP packet control 8.

## Control Flow

There is no runtime control flow inside this header slice. These constants influence control flow indirectly through register access code that token-pastes register and field names into shift/mask constants.

Typical consuming flow:

1. DCN 3.2 display code includes `dcn_3_2_0_sh_mask.h` with the matching DCN 3.2.0 offset header.
2. Register table macros select a register instance, for example a stream encoder, APG, DME, VPG, or SYM32 encoder register.
3. Field update helpers use the `__SHIFT` and `_MASK` constants to clear, position, write, or read specific MMIO bitfields.
4. Hardware state changes occur in the caller's MMIO read/write path, not in this header.

The repeated instance layout is control-flow relevant to callers: stream encoder 1 pairs with APG1, DME7, VPG7, and `DP_SYM32_ENC1`; stream encoder 2 pairs with APG2, DME8, VPG8, and `DP_SYM32_ENC2`; stream encoder 3 starts the analogous APG3/DME9/VPG9/`DP_SYM32_ENC3` group.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these macros to update hardware state for DisplayPort stream clocking, muxing, audio packet generation, metadata packet generation, video packet generation, symbol encoding, CRC capture, panel replay signaling, and local SRAM/memory power states.
- Several fields expose status/handshake state that software polls or clears, including reset-done bits, FIFO reset-done and overflow status, FIFO calibration status, metadata double-buffer pending/taken/missed flags, GSP pending/deadline-missed/double-buffer-pending flags, CRC done/valid bits, APG FIFO overflow, and VPG generic update-pending/conflict bits.
- Several fields are write controls with side effects in hardware, such as enable/reset bits, one-shot GSP trigger bits, frame/immediate packet update bits, clear bits, double-buffer enable bits, memory power force/disable fields, and CRC controls.

## Dependencies

- This header is included by DCN 3.2 code such as `display/dmub/src/dmub_dcn32.c`, GPIO factory/translator code under `display/dc/gpio/dcn32/`, `display/dc/irq/dcn32/irq_service_dcn32.c`, `display/dc/resource/dcn32/dcn32_resource.c`, `display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, and `amdgpu/gmc_v11_0.c`.
- The matching register-offset file, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, supplies the MMIO offsets and base-index constants for the registers whose fields are described here.
- AMD display register helper macros depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling for token pasting.
- The visible block shapes mirror neighboring ASIC headers such as DCN 4.2.0, but this file remains the authoritative field contract for DCN 3.2.0 consumers.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can cause callers to program the wrong hardware bits while still compiling cleanly.
- Macro spelling is part of the API. Changing instance numbers such as `APG2`, `DME8`, `VPG8`, or `DP_SYM32_ENC2`, or changing the `__SHIFT`/`_MASK` suffix pattern, can break token-pasting register tables.
- Chunk-local completeness checks need boundary awareness. The first visible register has only trailing masks, and the last visible register has only leading shifts.
- Repeated blocks are intentionally near-identical across instances. Copy/paste or generation drift can be hard to spot because most fields have the same masks but different instance prefixes.
- Status and clear fields often share a register with enable/control fields. Consumers must preserve unrelated bits when updating one field, usually through masked update helpers.
- Full-register masks like MSA data, spare, and byte-lane packet data are intentional and should not be flagged as over-broad without checking the corresponding register semantics.
- Several visible fields are hardware handshake fields (`*_PENDING`, `*_RESET_DONE`, `*_DONE_CLEAR`, `*_MISSED_CLR`). Incorrect polling or clear behavior in callers can cause display/audio packet timing faults even if the bit definitions are correct.

## Unresolved Cross-Chunk References

- Lines before 44692 contain the missing comment, shifts, and early masks for `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`.
- Lines after 47089 contain the remainder of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL8`, later `DP_SYM32_ENC3` SDP/audio/video/CRC/memory fields, and subsequent generated blocks.
- Offsets, base indexes, and absolute MMIO addresses are outside this chunk in the matching offset/base headers.
- Call-site behavior, including which fields are programmed during link setup, audio setup, metadata transmission, panel replay, CRC capture, reset, and power sequencing, is outside this generated header.
- Hardware reset values, write-one-to-clear semantics, and timing requirements are not encoded here; they must be inferred from register specifications or consuming driver code.
