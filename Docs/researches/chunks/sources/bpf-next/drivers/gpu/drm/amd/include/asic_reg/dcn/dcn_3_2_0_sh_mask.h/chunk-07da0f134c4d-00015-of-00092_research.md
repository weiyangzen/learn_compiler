## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register bitfield header. It defines `__SHIFT` and `_MASK` macros for display/output hardware blocks, not executable logic. The visible slice starts mid-file and covers DIG4 HDMI/TMDS controls, AFMT audio formatter instances `AFMT0` through `AFMT4`, DME metadata engines `DME0` through `DME4`, VPG generic packet engines `VPG0` through `VPG4`, and begins `DP_AUX0_AUX_CONTROL`.

Important symbol groups:
- `DIG4_HDMI_*`: HDMI control/status, audio packets, ACR packets, VBI packets, infoframes, generic packet scheduling, double-buffer control, AVMUTE/GC, ACR CTS/N values, and HDMI DB pending/taken controls.
- `DIG4_TMDS_*`: TMDS sync/control characters, feedback, DC balancing, control bit generation, pattern output, and digital backend enable/mode selection.
- `AFMT{0..4}_*`: per-DIG audio formatter masks for HDMI audio packet limits, channel layout/enable, DP audio stream ID, IEC 60958 channel-status fields, audio CRC/test ramp controls, audio FIFO/status bits, infoframe update/source, audio source select, and memory power state.
- `DME{0..4}_*`: metadata engine enable, HUBP requester selection, stream type, double-buffer pending/taken/clear/disable, missed-transmission status/clear, and DME memory power controls.
- `VPG{0..4}_*`: generic packet data byte access, frame/immediate update request and pending bits for generic packet slots `0..14`, lock/conflict status, VPG memory power state, ISRC packet indexed data, and MPEG infoframe payload/update bits.

Dependencies are implicit: these macros are consumed by AMD DRM/DC register access helpers elsewhere, likely through generated register lists and field-setting macros. The file itself has no visible includes or functions in this chunk; its API surface is the exact macro names and numeric constants.

Integration role is hardware ABI-level: driver code uses these constants to compose register writes and decode reads for DCN display engines. The repeated instance prefixes (`AFMT0`, `AFMT1`, etc.) indicate identical bit layouts across multiple display pipes, while address selection is handled outside this visible chunk.

Risks:
- Any incorrect mask/shift silently programs wrong hardware bits.
- Pending/taken/clear fields have side-effect semantics; confusing status bits with write-one-clear bits can cause lost updates.
- The macros use `L` integer literals, so callers should be careful with type width and sign when combining with wider register abstractions.
- This chunk is partial: `DP_AUX0_AUX_CONTROL__AUX_EN_MASK` is visibly truncated, and earlier file context is unavailable.

Study notes: treat this as authoritative register metadata, not hand-written logic. The naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-shifted mask. For repeated blocks, compare instance prefixes only; the field layout is largely identical across instances.
