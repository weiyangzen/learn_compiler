# Chunk Research: chunk_48b40306b10e_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 39710-42146

## Scope

This chunk is a generated-style AMD DCN 2.0 register field shift/mask header slice. It covers the tail of the DIG0 display encoder mask definitions, all visible DP0 display decoder field definitions in this range, a large DIG1 display encoder block, and the start of DP1 display decoder field definitions. It begins inside `DIG0_AFMT_GENERIC_2` with only the final byte mask visible, and it ends inside `DP1_DP_MSA_TIMING_PARAM3` before that register's high-word masks are complete.

There are no functions, structs, enums, or executable statements in this chunk. The public surface is entirely C preprocessor constants of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Shape

The chunk exports register bitfield metadata for DCN 2.0 display I/O programming:

- `__SHIFT` macros define the least significant bit position of a hardware register field.
- `_MASK` macros define the bit mask for isolating or updating the same field.
- Field definitions are grouped by register comments, with shifts generally listed first and masks following.
- Consumers combine these macros with register address definitions from `dcn_2_0_0_offset.h` and AMD register helper macros such as stream/link encoder field table builders and `REG_*` read/write/update helpers.

Major register families visible in the chunk:

- DIG0 AFMT and HDMI packet fields: generic payload bytes, generic packet line controls, HDMI ACR N/CTS values and status, audio infoframe fields, IEC 60958 channel-status fields, audio CRC controls/results, ramp test controls, audio/status/packet controls, VBI and infoframe controls, AFMT audio clock control, generic update controls, HDMI immediate-send controls, and force-disable.
- DIG0 digital backend and TMDS fields: backend source/mode/HPD selection, enable/symbol-clock state, lane enables, TMDS sync/control characters, feedback delay/select, DC balancer controls, generated control bits, and version/type.
- DP0 link and video fields under `dce_dc_dio_dp0_dispdec`: link control, pixel format, MSA colorimetry and misc, stream control, steer FIFO, video timing/N/M, link framing, HBR2 eye pattern, VBID, and interrupt control.
- DP0 DPHY and training fields: DPHY controls, training pattern selection, symbol generation, 8b/10b control, PRBS and scrambler control, CRC enable/control/results, MST CRC status, fast training and fast training status, bit-scrambler/symbol-replacement swap, and HBR2 pattern control.
- DP0 secondary packet, audio, metadata, and MST/MSO fields: `DP_SEC_CNTL*`, GSP enable/send/status/line fields, framing controls, audio N/M and readbacks, timestamp and ASP packet controls, MSE rate/update/SAT/link timing/misc/status, MSA timing params, MSO controls, DSC controls and bytes-per-pixel, double-buffer controls, MSA VBID misc, metadata transmission, and ALPM control.
- DIG1 frontend, HDMI, DME, AFMT, backend, and TMDS fields: front-end source/start/clock/pixel encoding/color format, output CRC, clock/test/random-pattern/FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic/GC/DB controls, metadata engine controls, ISRC and MPEG info packets, generic packet payload and header bytes, audio info/60958/CRC/ramp/status controls, backend/TMDS/lane/AFMT update controls, and force-disable.
- DP1 link, DPHY, secondary packet, audio, MSE, and partial MSA timing fields: analogous to the earlier DP0 definitions through `DP1_DP_MSA_TIMING_PARAM3`, but the chunk stops before all `DP1_DP_MSA_TIMING_PARAM3` masks are present.

## Control Flow

There is no runtime control flow in this chunk. Including this header only makes macro constants available at compile time.

Downstream control flow is supplied by AMD display driver code:

1. A DCN 2.0 component includes `dcn_2_0_0_offset.h` and `dcn_2_0_0_sh_mask.h`.
2. Component code maps logical stream/link encoder fields to register offsets, masks, and shifts.
3. Runtime helpers read, write, poll, or update memory-mapped hardware registers.
4. Values are shifted and masked using the constants from this chunk.

Examples visible elsewhere in the tree include `dcn20_stream_encoder.c` writing `AFMT_GENERIC_0` through `AFMT_GENERIC_7`, updating `AFMT_VBI_PACKET_CONTROL`, and programming HDMI/DP metadata packet fields, plus `dcn20_link_encoder.c` setting `TMDS_CTL_BITS.TMDS_CTL0` and using lane-enable fields.

## State And Invariants

This chunk defines immutable compile-time metadata, not mutable program state. The state represented by the constants is hardware register state in DCN display encoder and DisplayPort blocks.

Important invariants visible in this range:

- Most fields appear in shift/mask pairs with identical register and field names.
- Repeated DIG instances use the same layout pattern: `DIG0_*` and `DIG1_*` groups expose analogous AFMT, HDMI, TMDS, backend, lane, and force-disable fields.
- Repeated DP instances use the same layout pattern: `DP0_*` and `DP1_*` groups expose analogous link, DPHY, secondary packet, MSE, and MSA fields where both instances are visible.
- Generic AFMT payload registers pack four bytes per 32-bit register at shifts `0x0`, `0x8`, `0x10`, and `0x18`, with byte masks `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, and `0xFF000000L`.
- HDMI ACR CTS fields are 20-bit values shifted by `0xc` with mask `0xFFFFF000L`; ACR N fields are 20-bit values at shift `0x0` with mask `0x000FFFFFL`.
- Several pending/status/ack fields are one-bit latch-style fields, especially AFMT update pending bits, DP secondary packet send pending/deadline bits, CRC done bits, collision status/ack, audio mute status, and MSE update status.
- High-bit masks such as `0x80000000L`, `0xFFFF0000L`, and `0xFC000000L` are common and rely on the kernel register helpers treating these constants as 32-bit register masks.

Address block transitions visible in this slice:

- The initial DIG0 definitions inherit the preceding DIG0 address block from before line 39710.
- Line 40184 starts `dce_dc_dio_dp0_dispdec`.
- Line 40831 starts `dce_dc_dio_dig1_dispdec`.
- Line 41719 starts `dce_dc_dio_dp1_dispdec`.

## Dependencies

Direct dependencies are minimal because this is a constant header. Meaningful companion files and consumers include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`, which provides matching register offsets and base indices.
- DCN 2.0 display components that include this header, including `display/dmub/src/dmub_dcn20.c`, `display/dc/resource/dcn20/dcn20_resource.c`, `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dc/gpio/dcn20/hw_factory_dcn20.c`, and `drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c`.
- Stream and link encoder code under `display/dc/dio/dcn20`, which uses these fields through table macros and `REG_*` helpers.
- Hardware register specifications for DCN 2.0/DCIO, which are the source of truth for the bit positions and masks.

## Risks And Edge Cases

- The chunk starts mid-register: line 39710 is only `DIG0_AFMT_GENERIC_2__AFMT_GENERIC_BYTE11_MASK`; the register comment, shifts, and earlier masks for `DIG0_AFMT_GENERIC_2` are in the previous chunk.
- The chunk ends mid-register: `DP1_DP_MSA_TIMING_PARAM3` includes shifts and the first two masks, but the `DP_MSA_HSYNCWIDTH` and `DP_MSA_HSYNCPOLARITY` masks continue after line 42146.
- Generated repetition across `DIG0`/`DIG1` and `DP0`/`DP1` makes copy or regeneration errors easy to miss; transposing one field between instances can compile but program the wrong hardware lane, packet slot, or timing field.
- Consumers assume exact naming alignment between offset, mask, shift, and field table macros. A typo in register prefix, field name, `__SHIFT`, or `_MASK` can cause build failures or silent incorrect bit updates.
- Packet update and pending bits are timing-sensitive. Misprogramming AFMT generic update, HDMI generic immediate-send, DP GSP send, or DP secondary framing fields can produce stale metadata, missed packets, or packet collisions.
- Link training and PHY-related fields affect physical DisplayPort/TMDS behavior. Incorrect masks for DPHY, scrambler, PRBS, CRC, fast training, lane enable, or TMDS controls can cause link-training failures that appear far from the register definition.
- Full high-word masks and signed `L` suffix constants should remain consistent with existing AMD register helper casts; changing these literals can alter integer promotion behavior around bit 31.
- Several status/ack fields share registers with control fields. Callers need read-modify-write helpers that preserve unrelated bits and use the documented ack semantics.

## Unresolved Cross-Chunk References

- The complete `DIG0_AFMT_GENERIC_2` definition begins before line 39710; this chunk only shows its final byte-11 mask.
- The file header, include guard, earlier address blocks, and earlier DIG0 frontend/HDMI/generic-packet definitions are outside this chunk.
- Matching register address macros are in `dcn_2_0_0_offset.h`, not in this chunk.
- Runtime helper definitions and field-table macros such as stream/link encoder `SE_SF`/`LE_SF` users are outside this source slice.
- The DP1 block continues after line 42146 with the remaining `DP1_DP_MSA_TIMING_PARAM3` masks, `DP1_DP_MSA_TIMING_PARAM4`, MSO, DSC, later secondary packet controls, metadata, ALPM, and any subsequent address blocks.
- The chunk does not prove which of the visible status or pending bits are read-only, write-one-to-clear, or write-trigger bits; that requires the hardware spec or the out-of-chunk driver call sites.
