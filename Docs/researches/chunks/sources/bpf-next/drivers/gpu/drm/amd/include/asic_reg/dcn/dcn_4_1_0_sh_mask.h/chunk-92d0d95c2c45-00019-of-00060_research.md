## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register field header. It defines C preprocessor constants for bit shifts and masks used to access display-controller MMIO register fields. There are no functions, structs, includes, or runtime logic visible.

Important visible register groups:

- `HPD1`, `HPD2`, `HPD3`: hot-plug-detect status, interrupt control, enable/timer control, fast-train control, and toggle-filter delay fields.
- `HPO_TOP_*`: HPO top-level clock gating/test clock and IO enable fields.
- `DP_STREAM_MAPPER_CONTROL0..5`: maps DP streams to link targets.
- HDMI HPO blocks: `HDMI_LINK_ENC_*`, `HDMI_FRL_ENC_*`, `HDMI_STREAM_ENC_*`, and large `HDMI_TB_ENC_*` field sets for enable/reset, clocks, FRL training/jitter, FIFO status, packet scheduling, ACR, metadata, CRC, timing, and memory power.
- Audio/infoframe blocks: `AFMT4_*` and `APG0_*`/`APG1_*` define HDMI/DP audio packet, channel status, CRC, debug ramp, DTO, FIFO/status, and memory-power fields.
- Metadata/generic packet blocks: `DME4`, `DME5`, `DME6` and `VPG4`, `VPG5`, partial `VPG6` provide metadata engine control, packet data indexing, frame/immediate update, conflict status, ISRC/MPEG info, and memory power fields.
- DP stream/symbol blocks: `DP_STREAM_ENC0`, `DP_STREAM_ENC1`, and `DP_SYM32_ENC0` cover clocks, muxes, FIFOs, MSA payload registers, SDP/GSP controls, audio SDP, metadata packets, CRC, symbol counters, ALPM sleep/wake controls, and memory power.

Dependencies are implicit C preprocessor use: consumers combine `*_SHIFT` with `*_MASK` when reading or writing register fields. The chunk likely pairs with a corresponding address/register-name header, but that file is not visible here.

Integration role: this header is ABI/binary-tooling relevant because each constant encodes hardware register layout. Driver code using these macros can construct exact bitfield values for AMD display hardware without hard-coded magic numbers in call sites.

Risks:

- Any incorrect mask/shift silently writes the wrong hardware bits.
- Repeated indexed blocks (`HPD1..3`, `APG0..1`, `VPG4..6`, `DME4..6`, `DP_STREAM_ENC0..1`) are easy to copy/update incorrectly.
- Some fields are status/ack/clear style, such as `*_ACK`, `*_CLR`, `*_CLEAR`, `*_PENDING`, and `*_STATUS`; treating them like ordinary persistent config bits can cause missed interrupts or stale state.
- This is a partial chunk: it starts mid-definition and ends during `VPG6_VPG_GSP_FRAME_UPDATE_C...`, so completeness cannot be verified from the provided text.

Study notes: the naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Most masks are 32-bit hex constants with `L`. Single-bit fields use masks like `0x00000001L`; packed byte/nibble fields often use `0xFF`, `0xF`, or `0xFFFF` aligned by the shift. Repeated SDP/GSP controls share identical layouts across packet slots `0..14`, which is useful for writing table-driven register code but also requires exact index-to-register mapping elsewhere.
