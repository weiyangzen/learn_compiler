# Chunk Research: chunk_4f2a560794e7_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`  
Line range: 32192-34598

## Scope

This chunk is a generated AMD DCN 3.0.1 ASIC register shift/mask header slice. It exports C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` masks for MMIO register fields. There are no functions, structs, enums, runtime branches, loops, locks, or direct register accesses in this range.

The range starts in the middle of the `DP1_DP_GSP8_CNTL` mask list, then covers the end of DP1 secondary generic stream packet controls, complete DIG2-side VPG/AFMT/DME/DIG/DP2 field families, the beginning of DIG3-side VPG/AFMT/DME/DIG field families, and ends in the middle of `DIG3_HDMI_GENERIC_PACKET_CONTROL0`.

## Exported APIs And Macro Families

- `DP1_DP_GSP8_CNTL`, `DP1_DP_GSP9_CNTL`, `DP1_DP_GSP10_CNTL`, and `DP1_DP_GSP11_CNTL` expose secondary generic stream packet control fields for DP1 packet slots 8-11. Visible fields include MSO per-lane enables, packet enable, line reference, send-in-idle, explicit send, any-line send, pending/active/deadline-missed status, and target line number.
- `DP1_DP_GSP_EN_DB_STATUS` exposes double-buffer pending status bits for DP1 generic secondary packet enable state across GSP slots 0-11.
- `VPG2_*` and `VPG3_*` define video packet generator fields for generic packet data access, byte lanes, frame-update and immediate-update requests/pending bits for generic slots 0-14, generic conflict/ready status, memory power control/status, ISRC1/2 indexed data, and MPEG infoframe payload bytes.
- `AFMT2_*` and `AFMT3_*` define audio formatter fields for VBI/audio packet control, audio infoframe bytes, IEC 60958 channel-status words, audio CRC control/result, ramp generator controls, audio status, audio packet scheduling, infoframe control, audio source selection, and AFMT memory power.
- `DME2_*` and `DME3_*` expose dynamic metadata engine control fields: enable, line reference, line number, mode, repeat enable, version, and memory shutdown/deep-sleep controls.
- `DIG2_*` defines a broad digital encoder instance-2 field family: front-end control, output CRC, clock and test patterns, random pattern seed, FIFO status, HDMI metadata/control/status, audio and ACR packet controls, VBI/infoframe/generic packet controls, HDMI double-buffer controls, ACR values/status, AFMT bridge enable, back-end enable, TMDS controls, sync/DC-balance controls, version, lane enable, and force-disable bits.
- `DP2_*` defines DisplayPort instance-2 fields for link count/rate, pixel format, MSA colorimetry and miscellaneous fields, video stream control/timing, steering FIFO, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary packet controls and framing, audio M/N values and readbacks, timestamps, MSE/SAT controls and status, MSO/DSC controls, DP double-buffer controls, metadata transmission, DSC bytes-per-pixel, ALPM controls, GSP slots 8-11, and GSP enable double-buffer status.
- `DIG3_*` begins the digital encoder instance-3 field family and covers the same early blocks as DIG2 through HDMI generic packet control slot 0-7 definitions. The chunk includes front-end control, CRC/test-pattern/FIFO fields, HDMI metadata/control/status, audio/ACR/VBI/infoframe controls, and most of `DIG3_HDMI_GENERIC_PACKET_CONTROL0`.

## Control Flow And Programming Model

This header has no executable control flow. Runtime behavior is supplied by AMDGPU Display Core code that includes this file, pairs the shift/mask macros with companion register offsets, and performs register read/modify/write, polling, or interrupt handling.

The macro ordering follows hardware block order:

1. Finish late DP1 GSP control/status fields from the previous chunk.
2. Define DIG2 companion packet/audio/metadata blocks: VPG2, AFMT2, DME2, DIG2, and then the full DP2 register family.
3. Start the parallel DIG3-side packet/audio/metadata blocks: VPG3, AFMT3, DME3, and early DIG3 HDMI/TMDS-related fields.

The field names show the intended programming model. Generic packet slots are written through indexed data access registers, then latched through frame-update or immediate-update controls with pending status bits. HDMI/DP secondary packets have send, continuous-send, line-reference, lock, pending, and deadline-missed fields that external code must sequence around scan timing. CRC and test-pattern blocks use configure/enable/readback flows. DP DPHY, fast-training, MSE/SAT, MSO, DSC, ALPM, and double-buffer registers expose state-machine controls and status bits that must be driven by display-link training and stream programming code outside this header.

## State Represented

The macros represent hardware register state, not software-owned storage:

- DP1/DP2 generic secondary packet state: packet-slot enables, MSO lane enables, line targeting, send requests, active/pending/deadline status, and enable double-buffer pending bits.
- VPG2/VPG3 packet payload state: data index, four byte lanes per access, per-slot frame/immediate update requests, pending bits, conflict/ready status, ISRC payload bytes, MPEG info payload bytes, and memory power state.
- AFMT2/AFMT3 audio state: HDMI/DP audio packet scheduling, audio layout/channel count/coding/sample information, IEC 60958 channel status, CRC generation and results, ramp generator setup, packet status, source select, and memory power state.
- DME2/DME3 dynamic metadata state: enablement, transmission mode, line scheduling, repetition, control version, and memory power gating.
- DIG2/DIG3 digital encoder state: front-end enable/source selection, back-end enable, FIFO error/calibration/status bits, output CRC results, test-pattern/random-pattern controls, HDMI scrambling/deep-color/keepout/error status, ACR source/N/CTS/status values, VBI/infoframe/generic packet scheduling, double-buffer lock/taken/pending status, TMDS control characters, stereo sync, DC balancer controls, lane enables, and forced disable.
- DP2 link state: lane count/rate, pixel format, MSA/VBID override fields, video stream start/stop/timing, DPHY training and symbol controls, scrambler and CRC state, secondary data/audio packet framing, MSE/SAT allocation and status, MSO controls, DSC enable/bytes-per-pixel, metadata packet transmission, and ALPM sleep/standby request and pending state.

## Dependencies And Consumers

This chunk depends only on C preprocessor inclusion and the generated AMD register-header naming convention. The macros become useful only when paired with matching DCN 3.0.1 register address definitions, base indices, and AMDGPU DC register helper macros.

Likely consumers are Display Core modules that program DIG, DP, HDMI, VPG, AFMT, and DME instances through `REG_GET`, `REG_SET`, `REG_UPDATE`, or similar helpers. Those consumers must supply access policy, legal enum values, update-lock sequencing, polling timeouts, and interrupt clear behavior. None of those semantics are encoded in this file.

The field families in this range are instance-specific variants of repeated hardware templates. Correctness depends on exact macro spelling because downstream register tables often bind fields by token pasting or generated field lists.

## Risks

- The chunk starts mid-register at `DP1_DP_GSP8_CNTL`; its `__SHIFT` definitions and the register comment are in the previous chunk. A standalone consumer cannot reconstruct the complete DP1 GSP8 field set from this range alone.
- The chunk ends inside `DIG3_HDMI_GENERIC_PACKET_CONTROL0`; the final visible line is still part of the slot 0-7 generic packet mask list, and the following `DIG3_HDMI_GENERIC_PACKET_CONTROL6` and later DIG3 blocks are outside this range.
- Generated shift/mask headers have no type safety. A wrong mask, shift, or prefix can silently program the wrong hardware bits in display timing, packet scheduling, link training, or power-control paths.
- `DIG3_DIG_FIFO_STATUS` contains an apparent naming anomaly: `DIG0_DIG_FIFO_STATUS__DIG_FIFO_MAXIMUM_LEVEL__SHIFT` appears inside the DIG3 FIFO status block, while the matching DIG3 maximum-level mask is not present in this chunk. This may be generator drift, an intentional omitted alias, or a cross-instance typo; consumers expecting `DIG3_DIG_FIFO_STATUS__DIG_FIFO_MAXIMUM_LEVEL__SHIFT` would not find it here.
- Several fields use status/ack/clear/mask naming patterns, such as `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, and `*_MASK_MASK`. The header does not distinguish read-only, write-one-to-clear, sticky, or write-sensitive fields.
- Repeated DIG2/DIG3 and VPG/AFMT/DME instance families invite copy/paste assumptions. Similar layout does not prove identical reset values, access policies, or legal field encodings across instances.
- Multi-bit fields expose only width and position. Valid values for link rates, pixel formats, color depths, line numbers, DSC/MSO modes, MSE/SAT entries, and ALPM timing must come from hardware documentation or driver logic.

## Unresolved Cross-Chunk References

- Lines before 32192 contain the beginning of `DP1_DP_GSP8_CNTL` and the preceding DP1 secondary-packet, DSC, metadata, MSA/VBID, and ALPM fields.
- Lines after 34598 continue `DIG3_HDMI_GENERIC_PACKET_CONTROL0` and then likely define the remaining DIG3 HDMI generic packet control registers, ACR values/status, AFMT bridge, TMDS, version, lane enable, force-disable, and subsequent DP3 fields.
- Companion DCN 3.0.1 offset/base-index headers are required to map these field macros to MMIO addresses.
- Driver source outside this generated header is required to resolve legal enumerations, register sequencing, update-lock behavior, interrupt clear semantics, reset defaults, and whether the `DIG0_` prefix inside the DIG3 FIFO status block is intentional.
