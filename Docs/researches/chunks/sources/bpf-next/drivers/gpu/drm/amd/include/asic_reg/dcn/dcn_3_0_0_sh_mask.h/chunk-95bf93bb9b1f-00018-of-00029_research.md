## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

Partial view of a generated-style DCN 3.0 bitfield header. This chunk is entirely preprocessor definitions mapping register field names to `__SHIFT` and `_MASK` constants for display pipeline hardware blocks. It exposes the software-visible layout of MMIO registers rather than executable logic.

**Purpose**
This slice defines bit positions and masks for several display engine instances and sub-blocks:
- `VPG2_*` and `VPG3_*`: video packet generator fields for generic packets, ISRC, and MPEG infoframes.
- `AFMT2_*` and `AFMT3_*`: audio formatter control, audio infoframes, IEC 60958 channel-status words, CRC/test/ramp controls, and memory power state.
- `DME2_*` and `DME3_*`: display metadata engine enable, requestor selection, double-buffer state, and memory power controls.
- `DIG2_*` and `DIG3_*`: digital front-end/back-end, HDMI/TMDS, CRC/test patterns, FIFO state, metadata packet scheduling, generic packet send/update controls, and link/lane enable.
- `DP2_*`: DisplayPort link/video/MSA/DPHY/secondary-data/MSO/DSC/ALPM controls, including SDP/GSP scheduling and FEC/CRC/training knobs.

**Important symbols and configuration**
The main structural pattern is repeated `FIELD__SUBFIELD__SHIFT` and `FIELD__SUBFIELD_MASK` macros, for example:
- Front-end and mode selection: `DIG2_DIG_FE_CNTL__DIG_SOURCE_SELECT`, `DIG2_DIG_FE_CNTL__TMDS_COLOR_FORMAT`.
- HDMI audio/infoframe scheduling: `DIG2_HDMI_INFOFRAME_CONTROL0`, `DIG2_HDMI_ACR_PACKET_CONTROL`, `AFMT2_AFMT_AUDIO_PACKET_CONTROL`.
- DP stream/link state: `DP2_DP_LINK_CNTL`, `DP2_DP_VID_STREAM_CNTL`, `DP2_DP_LINK_FRAMING_CNTL`.
- DP physical/link training: `DP2_DP_DPHY_CNTL`, `DP2_DP_DPHY_TRAINING_PATTERN_SEL`, `DP2_DP_DPHY_FAST_TRAINING`.
- Secondary packet machinery: `DP2_DP_SEC_CNTL[1-7]`, `DP2_DP_GSP8_CNTL` through `DP2_DP_GSP11_CNTL`, `DIG2_HDMI_GENERIC_PACKET_CONTROL[0-10]`.
- Double-buffer and pending/taken handshakes recur across blocks: `*_DB_PENDING`, `*_DB_TAKEN`, `*_DB_TAKEN_CLR`, `*_EN_DB_PENDING`, `*_SEND_PENDING`.

This chunk also shows strong per-instance duplication: `*2_*` and `*3_*` blocks are structurally identical with only the instance prefix changed, consistent with generated ASIC headers.

**Dependencies and integration role**
There are no functions or data structures here; the header is consumed by register programming code that composes and extracts fields using these masks/shifts. The visible naming implies dependence on:
- matching register-address definitions for the same blocks,
- MMIO/register helper macros elsewhere that apply `SHIFT`/`MASK` pairs,
- hardware-specific sequencing logic for HDMI, DP, AFMT, and metadata paths.

Integration-wise, this file is part of the hardware ABI between the AMD display driver and DCN 3.0 display engines. Incorrect use would directly program the wrong register bits.

**Risks**
- No type safety: all fields are plain macros, so mixing the wrong block/instance is easy.
- Repetition across `2` and `3` instances raises copy/paste or generation-drift risk if one block changes and another does not.
- Many fields represent handshake/state bits (`PENDING`, `TAKEN`, `ACK`, `MISSED`, `STATUS`); misuse can cause subtle synchronization bugs rather than obvious failures.
- HDMI/DP packet scheduling fields (`LINE`, `LINE_REFERENCE`, `SEND_ANY_LINE`, `UPDATE_LOCK_DISABLE`) are timing-sensitive and easy to misconfigure.
- The chunk ends mid-definition in `DIG3_HDMI_GENERIC_PACKET_CONTROL10`, so this is not a complete view of the file.

**Study notes**
- Read this as a register schema, not business logic.
- Group by functional domain when studying: VPG packet payloads, AFMT audio framing, DME metadata, DIG HDMI/TMDS, then DP link/DPHY/secondary-data.
- The recurring `*_SHIFT`/`*_MASK` pairs reveal field widths and packing; `MASK` is often enough to infer bit span quickly.
- The repeated instance templates (`2`, `3`) are useful for recognizing which behavior is generic across display pipes versus truly block-specific.
- `DP2_DP_SEC_*` and `DIG*_HDMI_GENERIC_PACKET_CONTROL*` are the densest parts of this chunk; they appear to govern multi-packet secondary-data scheduling and are likely the highest-value area for follow-up tracing into register write sites.
