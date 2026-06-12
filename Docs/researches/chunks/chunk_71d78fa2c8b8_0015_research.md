# Chunk Research: chunk_71d78fa2c8b8_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 34767-37209

## Scope

This chunk is a generated register bitfield macro slice from the AMD DCN 1.0 ASIC register header. It defines `__SHIFT` and `_MASK` constants for portions of the DIG3, DP3, DIG4, DP4, and DIG5 display output blocks. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

The chunk begins in the middle of the `DIG3_AFMT_60958_0` register definition: lines before 34767 contain the corresponding `__SHIFT` constants, while the visible first lines contain only the `_MASK` constants for that same register. It ends in the middle of `DIG5_AFMT_ISRC1_1`: only the shifts and first two masks are visible, and the remaining masks continue after line 37209.

## APIs And Data Defined

The public surface of this chunk is preprocessor constants consumed by AMDGPU display code through register-access macros. The naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the 32-bit field mask, using `L`-suffixed integer literals.
- The repeated register prefixes map hardware instance numbers, for example `DIG3_*`, `DP3_*`, `DIG4_*`, `DP4_*`, and `DIG5_*`.

Visible DIG3 coverage includes AFMT channel-status/audio fields, audio CRC, test ramp controls, AFMT status and packet controls, generic VBI packet update bits, back-end control, lane enable, and TMDS generator controls. DIG3 then transitions into the DP3 address block at line 35088.

Visible DP3 coverage is a complete DisplayPort register field block from `DP3_DP_LINK_CNTL` through `DP3_DP_MSA_VBID_MISC`. It includes link status and lane configuration, pixel format/MSA timing, video stream control, DPHY training and CRC controls, secondary data packet framing/audio timing, MST MSE SAT/rate controls, MSO controls, DSC enable, dynamic metadata/security packet controls, debug controls, and VBID overrides.

Visible DIG4 coverage starts at the `dce_dc_dio_dig4_dispdec` address block on line 35656 and includes the front-end, output CRC, test pattern, FIFO status, HDMI packet/control/status fields, AFMT infoframe/audio/ISRC/generic packet fields, HDMI ACR fields, AFMT 60958 channel status, AFMT/BE/TMDS controls, and generic VBI update controls.

Visible DP4 coverage starts at the `dce_dc_dio_dp4_dispdec` address block on line 36443 and mirrors the DP3 block's field families for the next DisplayPort instance. The DP4 block also appears complete through `DP4_DP_MSA_VBID_MISC` before the DIG5 block starts at line 37011.

Visible DIG5 coverage begins at `dce_dc_dio_dig5_dispdec` and covers the early DIG/HDMI/AFMT subset: front-end control, output CRC, test pattern, FIFO status, HDMI control/status/audio/ACR/VBI/infoframe/generic packet control, HDMI GC, AFMT audio packet control 2, and the beginning of AFMT ISRC1 registers.

## Control Flow

There is no direct control flow in this chunk. Its constants influence control flow indirectly when display driver code composes register values, masks register reads, polls status bits, or acknowledges interrupt/status fields.

Typical downstream usage is expected to follow this pattern:

1. Select an instance-specific register address from a paired register-offset header or register list.
2. Use the `*_MASK` and `*__SHIFT` macros to pack a field value into a 32-bit register word or extract a field from a readback value.
3. Write control bits such as enable, reset, update, or ack fields, then poll status bits such as FIFO errors, CRC done, training status, stream status, generic update pending, or HDMI error interrupt.
4. Use parallel instance prefixes (`DIG3`/`DIG4`/`DIG5`, `DP3`/`DP4`) so common display code can drive multiple physical encoders through macro indirection tables.

Because this is only the mask/shift header, the actual sequencing constraints for link training, HDMI packet programming, audio enable, MST allocation, or DSC enable are outside this chunk.

## State And Data Effects

All state represented here is hardware register state, not C storage state. The macros are compile-time constants and do not allocate memory, mutate variables, acquire locks, or perform I/O by themselves.

The fields describe several classes of hardware state:

- Audio/AFMT state: HDMI/DP audio layout, channel enable, IEC 60958 channel-status fields, audio CRC generation/results, ramp test controls, valid bits, source selection, and HBR/OSF overrides.
- Packet state: HDMI audio/ACR/VBI/infoframe/generic packet send/continue/line fields, AFMT generic packet payload/header fields, MPEG/audio infoframe bytes, ISRC payload bytes, and generic update pending bits.
- Link/display state: DIG source selection, FE/BE enable, lane enable, TMDS control-pattern generation, DP link status, stream enable/status, MSA timing, VBID override, MSO, MST MSE SAT, DSC, and secondary data packet controls.
- Debug/test state: output CRC, DPHY CRC, PRBS/scramble controls, fast training, FIFO calibration/status, test/random/static patterns, debug controls, and swap controls.

Correctness depends on exact alignment between each field's shift and mask. For example, multi-bit fields such as `DP*_DP_SEC_CNTL2`, `DP*_DP_MSO_CNTL`, `DIG*_AFMT_VBI_PACKET_CONTROL1`, and HDMI generic packet line fields rely on masks that match the documented bit widths. A mismatch would silently corrupt adjacent hardware fields during read-modify-write operations.

## Dependencies

This chunk depends on the broader generated register-header ecosystem in the AMDGPU DCN driver:

- Paired register address headers define the actual register offsets that correspond to these mask/shift names.
- AMD display register helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent generated-table accessors depend on this naming convention to combine register addresses with field masks and shifts.
- Instance tables elsewhere in the DCN codebase likely map logical encoder/link instances onto the `DIG3`/`DIG4`/`DIG5` and `DP3`/`DP4` macro families.
- Hardware programming code outside this header supplies semantic values for DP link training, HDMI/DP audio packet control, MST allocation, DSC enable, infoframes, ISRC payloads, and CRC/test modes.

The chunk itself includes no header guards or includes in the visible range; those belong to other chunks of the same file.

## Risks

- The chunk is generated-looking but not self-validating. A single wrong literal can compile cleanly while causing incorrect register programming or status extraction.
- The chunk starts and ends inside register definitions. Local-only review cannot verify the complete `DIG3_AFMT_60958_0` or `DIG5_AFMT_ISRC1_1` field sets.
- Repeated instance blocks are vulnerable to copy/paste or generation skew. DP3 and DP4 should normally have identical field layouts; DIG4 and DIG5 share many early register layouts. Any unintended difference should be checked against hardware XML/spec sources.
- Many fields are write-one-to-ack, pending, status, or enable controls. Incorrect masks can acknowledge the wrong condition, leave pending bits uncleared, or flip unrelated control bits during read-modify-write.
- Some masks use high bits such as `0x80000000L`. On platforms where plain `long` width differs, these are still preprocessor constants, but downstream casts should treat register words as unsigned 32-bit values to avoid sign-extension surprises.
- This header exposes raw hardware definitions without semantic constraints. Valid value ranges, required ordering, polling timeouts, and instance availability must be enforced by consumers.

## Unresolved Cross-Chunk References

- `DIG3_AFMT_60958_0` shifts and earlier DIG3 AFMT audio info fields precede line 34767.
- The remaining `DIG5_AFMT_ISRC1_1` masks and later DIG5 AFMT/HDMI/TMDS/DP blocks continue after line 37209.
- Header guards, include context, register offset definitions, and generated provenance are outside this chunk.
- Consumers that bind these macros into register tables and perform actual hardware access are outside this file range.
- Whole-file comparison is needed to confirm that all repeated DIG and DP instance blocks remain structurally synchronized across DIG0-DIG5 and DP0-DP5.
