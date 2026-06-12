# Chunk Research: chunk_5bae435cc422_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`  
Line range: 41796-44209

## Scope

This chunk is a header-only slice of generated AMD DCN 3.1.4 ASIC register field definitions. It exports preprocessor constants for bit shifts and bit masks, with no C functions, structs, runtime branches, or storage definitions. Consumers are expected to combine these `__SHIFT` and `_MASK` constants with register addresses and read/modify/write helpers defined elsewhere in the AMDGPU Display Core stack.

The slice starts in the middle of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` mask definitions and ends in the middle of `DP3_DP_DPHY_8B10B_CNTL`. The visible content contains 2,168 `#define` entries grouped by register comment headers.

## API Surface

The public surface is the macro namespace for several display pipeline instances:

- `DIG2_*`: tail of DIG2 HDMI generic packet control, HDMI general-control/deep-color/ACR, AFMT, DIG back-end, TMDS, version, and force-disable field masks.
- `DP2_*`: nearly complete DP2 DisplayPort link, video timing, DPHY, secondary packet, multi-stream, MSO, DSC, metadata, ALPM, GSP, and AUX-less ALPM field masks.
- `VPG3_*`: VPG3 generic packet data access, generic packet frame/immediate update state, status, memory power, ISRC data, and MPEG infoframe fields.
- `AFMT3_*`: AFMT3 VBI/audio packet, audio infoframe, IEC 60958 channel status, audio CRC, ramp/test, status, interrupt placeholder, source select, and memory power fields.
- `DME3_*`: DME3 metadata engine control and memory power fields.
- `DIG3_*`: DIG3 front-end, CRC/test/fifo, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packets, AFMT, DIG back-end, TMDS, version, and force-disable fields.
- `DP3_*`: beginning of DP3 DisplayPort link, pixel format, MSA, stream control, steer FIFO, DPHY, video timing, framing, VBID, interrupt, symbol, and 8b/10b control fields.

Macro naming follows the local generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field start bit.
- `<REGISTER>__<FIELD>_MASK` gives the full bit mask as a 32-bit literal with `L` suffix.
- Register group comments such as `//DP2_DP_SEC_CNTL2` delimit field sets but do not define symbols.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative:

1. A partial DIG2 HDMI generic packet control group continues from the previous chunk.
2. DIG2 HDMI, AFMT, back-end, and TMDS field definitions finish the DIG2 display encoder-related section.
3. The `dce_dc_dio_dp2_dispdec` address block introduces DP2 definitions, covering link setup, stream enable/disable, PHY training/test/CRC, secondary data packet handling, MST/MSO controls, metadata, GSP, and ALPM.
4. VPG3, AFMT3, and DME3 address blocks define packet generation, audio formatting, and metadata engine fields for the DIG3 path.
5. The `dce_dc_dio_dig3_dispdec` block defines DIG3 core, HDMI, AFMT, and TMDS fields, mirroring much of the earlier DIG2 naming pattern with instance number 3.
6. The `dce_dc_dio_dp3_dispdec` block begins DP3 definitions and continues into the next chunk.

Runtime behavior is created by downstream code that includes this header and writes hardware registers using the masks. Important visible state-machine/control bits include stream enable/status, link training complete/status, generic packet send/pending/active/deadline fields, double-buffer pending fields, FIFO overflow flags/acks, CRC enable/result-valid, metadata DB pending/taken/missed, ALPM wake/sleep state, FEC active/ready state, and interrupt mask/status/clear bits.

## State Encoded By The Macros

This chunk maps hardware register state into named bitfields. Significant state categories are:

- HDMI generic packet state: DIG2 and DIG3 expose `HDMI_GENERIC0` through `HDMI_GENERIC14` send, continuous-send, line-reference, immediate-send, pending, line-number, enable double-buffer pending, and update-lock-disable fields.
- HDMI control and timing state: DIG3 includes HDMI enable/status, deep-color and pixel packing controls, clock channel rate, ACR source/auto-send/layout, VBI null/send behavior, infoframe update, GC AVMUTE, ACR N/CTS status, and DB control fields.
- DP2 link/video/PHY state: DP2 exposes link training complete/status, pixel encoding/depth, lane count, stream enable/status/disabling, TU size and overflow, MSA timing/colorimetry/VBID, link framing, DPHY FEC/scrambler/bypass/training pattern/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, and test pattern controls.
- DP2 packet and stream metadata state: `DP2_DP_SEC_*`, `DP2_DP_GSP*`, `DP2_DP_MSE_*`, `DP2_DP_MSO_*`, `DP2_DP_SEC_METADATA_TRANSMISSION`, and `DP2_DP_DB_CNTL` fields describe secondary packet, generic stream packet, MST allocation timing, MSO segmenting, metadata, and double-buffer behavior.
- DP2 power management state: `DP2_DP_ALPM_CNTL` and `DP2_DP_AUXLESS_ALPM_CNTL*` expose sleep/wake sequencing, PHY standby/sleep, FEC transition pending bits, hardware ALPM mode status, wake interrupt state, frame/line numbers, and sleep pattern selection.
- VPG3 packet RAM/update state: indexed packet data bytes, generic packet frame/immediate update and pending bits for packet slots 0-14, conflict/lock status, memory power state, ISRC bytes, and MPEG infoframe bytes.
- AFMT3 audio state: audio layout/channel enable/stream ID, audio infoframe bytes, IEC 60958 channel-status fields, CRC controls/results, ramp generator controls, FIFO overflow and enable-change acknowledgements, source select, and memory power.
- DME3 metadata state: metadata engine enable, stream type, HUBP requestor ID, double-buffer pending/taken/clear/disable, missed-transmission status/clear, and DME memory low-power fields.
- DIG3 encoder state: source selection, stereosync, bypass/split-link/input-pixel selection, Dolby Vision, CRC/test/random/fifo, back-end enable/reset, TMDS character/control generation, and force-disable/version state.
- DP3 beginning state: same class of DP link/video/PHY fields as the beginning of DP2, but only through the first masks of `DP3_DP_DPHY_8B10B_CNTL` in this chunk.

## Dependencies And Integration

The chunk depends on the rest of `dcn_3_1_4_sh_mask.h` for surrounding include guards, adjacent register groups, and full macro continuity. It also depends on companion ASIC register headers for register addresses and register index definitions; this file only provides masks and shifts.

Downstream dependencies are likely AMD Display Core register access layers that use generated macros in patterns such as field extraction, field insertion, and read/modify/write. Because these are preprocessor definitions, no linker-visible ABI is produced. The integration contract is textual and compile-time: macro names and values must match the hardware register specification exactly.

The `DIG2`, `DP2`, `VPG3`, `AFMT3`, `DME3`, `DIG3`, and `DP3` prefixes imply repeated hardware instances. Code that abstracts per-DIG or per-DP behavior likely relies on consistent field names across numbered instances, so instance-number drift or missing fields can break macro table generation or per-instance register programming.

## Risks

- Boundary truncation risk: the line range begins after the `DIG2_HDMI_GENERIC_PACKET_CONTROL0` `__SHIFT` entries and after its first packet-slot masks, so this chunk alone cannot validate that group.
- Boundary truncation risk: the line range ends after `DP3_DP_DPHY_8B10B_CNTL__DPHY_8B10B_RESET_MASK`; the remaining DP3 8b/10b masks and subsequent DP3 blocks must be checked in the next chunk.
- Generated-value risk: a single wrong hex mask or shift silently changes hardware programming. The repetitive pattern makes human review error-prone, especially for packet slots, pending/status bits, and high-bit masks such as `0x80000000L`.
- Semantic risk: several fields are status/ack/clear/pending bits, not ordinary configuration bits. Misusing masks without observing hardware write-one-to-clear or double-buffer timing semantics can cause missed interrupts, stale pending bits, or dropped metadata/packet updates.
- Instance-copy risk: DIG2 and DIG3, and DP2 and DP3, share many patterns but are not fully identical within this chunk. Automated consumers should not assume every instance has the same complete visible field set from this slice alone.
- Literal-type risk: masks use `L` suffix and include high bits. Consumers should use unsigned-width-safe operations when shifting, masking, or complementing these values.
- Documentation gap: register comments identify blocks but the header does not encode read/write permissions, reset values, side effects, or timing requirements. Those must come from hardware specs or higher-level driver code.

## Unresolved Cross-Chunk References

- The start of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` is in a previous chunk; this report only sees packet-slot 3-7 masks at the beginning of the range.
- Earlier DIG2 blocks and address block headers are not visible here, so the full DIG2 context and whether preceding HDMI/AFMT definitions are complete must be resolved during merge.
- The DP3 block is incomplete in this range. It starts at line 44058 and continues beyond line 44209, so later DP3 DPHY and secondary-packet definitions must be reconciled with the next chunk.
- Include guards, file-level provenance, generated-source comments, and any macro helper definitions are outside this chunk.
- The register address definitions that pair with these mask/shift macros are in companion headers, not in this slice.
