# Chunk Research: chunk_58a67541e1ef_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 42635-45035

## Scope

This chunk is a generated-style slice of the DCN 4.2.0 register shift/mask header. It defines preprocessor constants for AMD display hardware register fields; it contains no functions, structs, enums, executable statements, storage objects, or conditional compilation.

The requested range contains 2,169 `#define` lines across 217 visible register comment blocks: 1,083 `__SHIFT` constants and 1,086 `_MASK` constants. The count mismatch is due to chunk boundaries: the range starts inside `DIG2_DIG_TEST_PATTERN` after its shift definitions and first two masks, and ends after only the `DIG3_TMDS_STEREOSYNC_CTL_SEL__SHIFT` macro while its mask continues after the range.

## APIs And Data Defined

The exported API is the global C preprocessor macro namespace used by AMDGPU register helpers:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register surfaces in this range:

- Tail of `DIG2` display encoder definitions for the `dce_dc_dio_dig2_dispdec` block: random/test pattern seed and FIFO controls; HDMI metadata, audio, ACR, VBI, generic packet, general control, double-buffer, and ACR status registers; DIG front-end/back-end audio/clock/source controls; TMDS control, feedback, sync character, control-bit, DC balancer, and CTL generator fields; and `DIG2_DIG_VERSION`.
- Full `DP2` DisplayPort block for `dce_dc_dio_dp2_dispdec`: link control/status, pixel format and MSA fields, stream enable/timing/M/N generation, link framing, DPHY training/FEC/scrambler/CRC/PRBS/test-symbol controls, TU and steer FIFO status, secondary packet/audio/GSP controls, MST/MSE/MSO slot allocation and status fields, double-buffer controls, ALPM and auxless ALPM fields, symbol counters, panel replay tunneling fields, and fast-training controls/status.
- `VPG3` video packet generator block for `dce_dc_dio_dig3_vpg_vpg_dispdec`: generic packet indexed data access, frame/immediate updates for generic slots 0-14 with pending status, generic lock/conflict status, memory power fields, and ISRC data access.
- `APG3` audio packet generator block for `dce_dc_dio_dig3_apg_apg_dispdec`: reset/enable controls, DP audio stream ID/channel override, debug generator and packet source selection, ACP and audio info debug fields, IEC 60958 channel status fields, audio CRC controls/results, ramp generator fields, status/overflow fields, debug DTO settings, memory power, and spare field.
- `DME3` dynamic metadata engine block for `dce_dc_dio_dig3_dme_dme_dispdec`: metadata hub requestor ID, engine enable, stream type, double-buffer pending/taken/disable fields, missed-transmission status/clear, and DME memory power fields.
- Start of `DIG3` display encoder definitions for `dce_dc_dio_dig3_dispdec`: FE/BE source, clock, enable, FIFO, CRC, test/random pattern, HDMI metadata/audio/ACR/VBI/generic packet/DB fields, and the first TMDS controls through the `DIG3_TMDS_STEREOSYNC_CTL_SEL` shift.

Prefix distribution in this slice is 526 `DIG2` defines, 850 `DP2` defines, 152 `VPG3` defines, 134 `APG3` defines, 26 `DME3` defines, and 481 `DIG3` defines.

## Control Flow

There is no runtime control flow in this chunk. The only observable order is generated register-map order:

1. Continue the already-open DIG2 display encoder block.
2. Enter `dce_dc_dio_dp2_dispdec` and define the DisplayPort 2 field map.
3. Enter DIG3-side VPG, APG, and DME packet/metadata sub-blocks.
4. Enter the DIG3 display encoder block and define it through the first TMDS stereo-sync field.

Runtime sequencing, polling, locking, double-buffer commits, interrupt acknowledgement, packet scheduling, and link-training decisions are implemented by driver code that includes this header and combines these masks with matching register offset macros.

## State And Data Effects

This header chunk has no direct state effects. It does not perform MMIO, mutate driver state, allocate memory, take locks, or communicate with firmware.

The constants indirectly control hardware state when consumers use them to compose register writes or decode register reads. Visible state surfaces include:

- DIG2/DIG3 encoder enable, reset, clock-gate visibility, source selection, audio muxing, FIFO reset/calibration/error reporting, output CRC, generated test patterns, and TMDS control generation.
- HDMI packet state including metadata enable/missed status, scrambling/deep-color/Dolby Vision controls, AVMUTE, audio packet errors, ACR CTS/N values, generic packet send/continuous/immediate-send state, per-packet line numbers, update-lock controls, and double-buffer pending/taken status.
- DP2 link and stream state: link training complete/status, pixel encoding and component depth, MSA timing/misc/VBID fields, stream enable/status, M/N generation, framing, FEC and DPHY status, scrambler/PRBS/CRC controls, secondary packet enable/send/pending/deadline fields, MST slot allocation, MSO secondary-packet enables, ALPM sleep/wakeup/FEC state, and fast-training status.
- VPG3 packet RAM/indexed-data state, generic packet frame/immediate update triggers, pending bits, generic conflict/lock status, ISRC indexed data, and VPG memory power state.
- APG3 audio/debug generation state, packet source selection, IEC 60958 channel status payload fields, CRC/ramp test controls, FIFO overflow status/clear, DTO configuration, and APG memory power state.
- DME3 metadata transmission state, including engine enable, stream type, metadata double-buffer state, missed transmission reporting/clear, and memory power controls.

## Dependencies

Visible and inferred dependencies:

- Paired register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`; these shift/mask macros only describe fields, not MMIO addresses.
- AMDGPU DCN display code consumes these macros through register helper layers that shift field values, apply masks, and issue MMIO reads/writes.
- This file is likely generated from an ASIC register database. The hardware database and display IP specification are external to this chunk and define whether fields are read-only, write-one-to-clear, double-buffered, reserved, or normal controls.
- Macro names are global after inclusion. Correctness depends on the DCN 4.2.0 namespace remaining synchronized across generated offset, shift/mask, and any register-list headers.
- Several fields depend on protocol-level behavior outside this header: HDMI generic packet scheduling, DP secondary data packet/GSP ordering, MST/MSE slot allocation, ALPM wake/sleep sequencing, and fast link training.

## Risks And Invariants

- Boundary risk: lines 42635-42638 contain only the last four masks for `DIG2_DIG_TEST_PATTERN`; the register comment, all shifts, and earlier masks are before this chunk.
- Boundary risk: line 45035 defines only `DIG3_TMDS_STEREOSYNC_CTL_SEL__TMDS_STEREOSYNC_CTL_SEL__SHIFT`; the matching mask and following TMDS sync/DC-balance/generator fields are after this chunk.
- The chunk mixes writable controls, status bits, pending bits, acknowledge/clear bits, and readback fields. Consumers must preserve the semantic differences; for example `*_PENDING`, `*_STATUS`, `*_MISSED`, `*_ACK`, `*_CLR`, and readback fields are not interchangeable with enable bits.
- Double-buffered fields appear repeatedly across HDMI, DP, VPG, DME, and panel replay controls. Incorrect masks can make software believe an update is pending/taken on the wrong packet slot or can commit a stale line-number/enable value.
- Generic packet macros are highly repetitive across packet slots 0-14 for both HDMI and VPG. Copy or generation errors are difficult to spot because adjacent fields often differ only by slot number and bit offset.
- DP2 secondary packet and GSP fields interleave enable, send, pending, active, deadline-missed, any-line, line-reference, and line-number controls. Incorrect use can produce missing or late secondary data packets, especially in MST/MSO paths.
- DP2 ALPM and fast-training fields are timing-sensitive. Misprogramming sleep/wakeup line numbers, immediate/pending controls, FEC enable timing, or training state bits can affect link stability and panel wake behavior.
- DPHY/FEC/scrambler/CRC/test-pattern definitions affect link bring-up and diagnostics. A wrong shift/mask here could produce failed training, misleading CRC status, or incorrect lane/link test symbols.
- APG3 and DME3 memory power controls must be coordinated with active packet/audio/metadata operation. Incorrect preservation of power-state fields could cause packet loss or stale status reads.
- Reserved bits are mostly not named in this visible range, so consumers should avoid broad register writes and should use read-modify-write helpers where required by the register contract.

## Unresolved Cross-Chunk References

- The beginning of `DIG2_DIG_TEST_PATTERN`, including its comment, shift macros, and the masks for `DIG_TEST_PATTERN_OUT_EN` and `DIG_HALF_CLOCK_PATTERN_SEL`, is before this chunk.
- Earlier DIG2 front-end, clock, enable, output CRC, and clock pattern definitions are before line 42635 and are needed for a complete DIG2 display encoder view.
- The rest of the DIG3 TMDS block begins after this chunk, including the matching mask for `DIG3_TMDS_STEREOSYNC_CTL_SEL` and subsequent sync character, DC balancer, and CTL generator definitions.
- Later DIG3 display encoder and any following DP/VPG/APG/DME blocks are outside this chunk.
- Matching offset definitions, register access wrappers, protocol sequencing code, interrupt handlers, and hardware ownership/firmware rules are outside the requested range.
