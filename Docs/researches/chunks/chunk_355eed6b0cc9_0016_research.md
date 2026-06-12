# Chunk Research: chunk_355eed6b0cc9_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 37442-39849

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 register shift/mask header. It contains 2,167 preprocessor definitions, all shaped as `#define <REGISTER>__<FIELD>__SHIFT <bit>` or `#define <REGISTER>__<FIELD>_MASK <bitmask>`. There are no functions, structs, enums, executable statements, or include-guard boundaries in this range.

The chunk starts mid-register with the final four masks for `DP4_DP_ALPM_CNTL`, then covers complete `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL` and `DP4_DP_GSP_EN_DB_STATUS`. It then defines the `DIG4` display encoder/front-end/back-end, HDMI, generic packet, AFMT, and TMDS fields. The later portion covers repeated AFMT audio-format blocks for AFMT0 through AFMT4, DME metadata engine blocks for DME0 through DME3, VPG generic-packet metadata blocks for VPG0 through VPG3, and ends at the first three shift definitions of `DME4_DME_CONTROL`.

## APIs And Data Defined

- The public API surface is macro-only bitfield metadata for DCN 3.1.5 MMIO registers. Consumers combine these definitions with matching register offset macros to read, write, or update fields safely.
- `*_SHIFT` macros define the least-significant bit position of a field. `*_MASK` macros define the full field mask in the 32-bit register word.
- `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL` expose DisplayPort secondary generic-stream packet controls: MSO lane enable nibbles, enable/send bits, line reference, idle/send-any-line options, pending/active/deadline status bits, and 16-bit line numbers. `DP4_DP_GSP_EN_DB_STATUS` reports double-buffer pending state for GSP0 through GSP11.
- `DIG4` macros cover the fourth digital encoder path: front-end source select/start/Dolby Vision flags, output CRC controls/results, clock and test patterns, random-pattern seed, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet registers, HDMI double-buffer state, ACR CTS/N fields, backend enable/mode/HPD selection, TMDS control characters, TMDS DC balancing, TMDS control-bit generation, version, and force-disable.
- `AFMT0` through `AFMT4` repeat the same audio formatter register layout for each digital instance. These include HDMI audio packet scheduling, audio layout/channel enable/DP stream ID/HBR override, audio infoframe payload fields, IEC 60958 channel-status fields, audio CRC controls/results, ramp/test pattern controls, audio status, sample-send controls, source select, and AFMT memory power fields.
- `DME0` through `DME3` provide metadata engine field definitions for HUBP requestor selection, engine enable, stream type, metadata double-buffer pending/taken/clear/disable, transmission-missed status/clear, and memory power controls. `DME4_DME_CONTROL` begins in this chunk but only its first three shifts are visible.
- `VPG0` through `VPG3` provide video packet generator definitions for generic packet RAM access/data bytes, frame-update and immediate-update controls for generic packets 0-14 plus their pending bits, generic lock/conflict status, memory power, ISRC data access/data bytes, and MPEG infoframe payload/update fields.

## Control Flow

There is no runtime control flow in this header chunk. The generated macros participate in control flow indirectly through register-access helpers in AMD display code:

1. A DCN 3.1.5 component includes this shift/mask header and the matching offset header.
2. Register tables or token-pasting helper macros select a register and field by name.
3. Generic read/modify/write helpers use the `MASK` and `SHIFT` values to encode a field into a 32-bit MMIO register or decode a field from a register read.
4. Hardware behavior then follows from the programmed field: packet send requests may become pending/active, audio and HDMI packet state may be double-buffered, CRC/test-pattern blocks may start or report results, and metadata/VPG updates may wait for frame or immediate update handshakes.

The visible handshaking patterns are important even though they are not executable here: many groups define command bits alongside `*_PENDING`, `*_ACTIVE`, `*_TAKEN`, `*_CLR`, `*_ERROR`, or `*_MISSED` bits, implying that consumers must sequence writes and polls against hardware status.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Consumers of these macros affect hardware register state in DP4 secondary packet scheduling, DIG4 video encoding, HDMI/AFMT audio packet generation, TMDS test/control generation, DME metadata transmission, and VPG generic/ISRC/MPEG info packet memory.
- Double-buffer state appears in several families: `DP4_DP_GSP_EN_DB_STATUS`, `DIG4_HDMI_DB_CONTROL`, `DIG4_HDMI_GENERIC_PACKET_CONTROL10`, and DME metadata `DB_PENDING`/`DB_TAKEN` fields. These fields represent pending hardware-visible state transitions rather than simple software variables.
- Error/status fields include FIFO level errors, HDMI audio/VBI/error interrupts, Dolby Vision metadata missed, GSP send deadline missed, AFMT audio FIFO overflow and enable-change status, VPG generic conflicts, and DME metadata transmission missed.
- Memory/power state fields appear in AFMT memory power, DME memory control, and VPG memory power registers. Misprogramming these can affect whether packet or metadata RAM is accessible.

## Dependencies

- This file is the shift/mask half of a generated register contract. It depends on the matching DCN 3.1.5 offset definitions for actual register addresses, normally in `dcn_3_1_5_offset.h`.
- Consumers generally come from AMDGPU display DCN code that uses register tables and helper macros to combine `mm<REGISTER>` offsets with `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- The logical dependencies are display protocols and hardware blocks: DisplayPort secondary data packets, HDMI infoframes and ACR/audio packets, TMDS encoding, AFMT audio formatter state, DME dynamic metadata, and VPG packet RAM.
- Repeated instance prefixes (`AFMT0`-`AFMT4`, `DME0`-`DME4`, `VPG0`-`VPG3`, `DIG4`, `DP4`) must line up with the corresponding instance offsets and register tables elsewhere. The numeric masks are not self-describing without those offsets.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any changed shift or mask can silently corrupt MMIO field encoding while still compiling.
- Names are part of the API. Token-pasting register macros require exact prefix, register, field, and suffix spelling, including instance numbers and the double-underscore `__SHIFT` convention.
- Shift/mask pairs must remain consistent. For example, fields at shift `0x10` with mask `0xFFFF0000L` encode 16-bit line numbers, while single-bit pending/status fields use one-hot masks at the matching bit position.
- The chunk contains many repeated per-instance blocks. Copy/paste or generator errors that mix `AFMTn`, `DMEn`, or `VPGn` prefixes would compile but drive the wrong hardware instance.
- Several registers expose command/status handshakes. Treating status bits such as `*_PENDING`, `*_ACTIVE`, `*_TAKEN`, `*_ERROR`, or `*_MISSED` as ordinary writable configuration fields can cause missed updates or uncleared hardware conditions.
- Wide masks such as generic packet control fields using high bits through bit 31 must remain unsigned-safe in consumers. The header uses `L` constants, including masks such as `0x80000000L`; downstream code should avoid sign-sensitive assumptions.
- This requested range is not a standalone header. It starts after earlier `DP4_DP_ALPM_CNTL` shifts and masks and ends before the rest of `DME4_DME_CONTROL`, so chunk-local completeness checks will see intentional boundary splits.

## Unresolved Cross-Chunk References

- Lines before 37442 contain the beginning of `DP4_DP_ALPM_CNTL`, including the shifts and earlier masks for the fields whose final masks appear at the start of this chunk.
- Lines after 39849 contain the remainder of `DME4_DME_CONTROL`, its masks, likely `DME4_DME_MEMORY_CONTROL`, and later VPG/DME or other generated register blocks.
- The corresponding `dcn_3_1_5_offset.h` register offsets and base-index data are outside this chunk, so absolute MMIO addresses cannot be resolved here.
- The consuming C code that sequences DP GSP sends, HDMI generic packet updates, AFMT audio setup, DME metadata transmission, and VPG packet writes is outside this header. This chunk reveals the field names and handshakes but not the policy for when they are programmed.
- The hardware register generator or ASIC source database is not visible, so reserved bits, reset values, access permissions, and protocol-specific value enumerations cannot be verified from this chunk alone.
