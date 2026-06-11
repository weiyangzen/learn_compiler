## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is the tail of an AMD DCN 3.1.5 ASIC register shift/mask header. It contains C preprocessor constants for extracting or composing bitfields in display/audio-related hardware registers. The chunk starts mid-token (`K 0x00F00000L`), so the immediately preceding macro is not visible.

Important symbols are `#define` pairs ending in `__SHIFT` and `__MASK`. The largest visible block repeats the same Azalia/HDA input endpoint register layout for `AZF0INPUTENDPOINT1` through `AZF0INPUTENDPOINT7`, covering converter format, channel/stream IDs, digital converter control, stream formats, supported size/rates, pin/widget capabilities, unsolicited responses, pin sense, widget control, multichannel enable/mute/channel IDs, HBR capability/enable, channel allocation, hot plug control, forced unsolicited response payloads, configuration defaults, LPIB snapshots, input status, and audio infoframe fields.

The endpoint macros encode important ABI-level hardware details: channel counts at low bits, sample format fields in bits 4-15, digital converter status/control bits such as `DIGEN`, `NON_AUDIO`, `CC`, and `KEEPALIVE`, HDMI/DP capability bits, presence detect at bit 31, audio enable at bit 31, and infoframe valid at bit 31. Multichannel controls pack four channels per register, with enable/mute bits and 4-bit channel IDs; `MULTICHANNEL_ENABLE2` extends this for channels 4-7.

The final visible address blocks define debug selector/readout bit shifts for `DSCC`, `DSCCIF`, and `DSC_TOP`. Most debug fields are full-register or shift-zero placeholders, while `DSCC_DEBUG_8` exposes per-buffer `INITIAL_XMIT_DELAY_REACHED` bits for buffers 0-3.

Dependencies are purely preprocessor-level: this header provides constants but no functions, types, storage, or includes in this chunk. Its integration role is to support AMD DRM/DCN register access code that reads, masks, shifts, and writes MMIO or indirect hardware registers using stable generated names.

Main risks are hardware-description drift and copy/paste/generated repetition: a single wrong shift or mask would silently program or decode the wrong hardware bit. The `0x80000000L` masks also rely on consumers handling these constants with suitable unsigned/register-width types. Since this is a partial chunk, include guards, file provenance comments, and any companion address definitions are not visible here.

Study notes: treat this file as generated register metadata, not hand-authored logic. The useful reading pattern is to group by `addressBlock`, then by register, then pair each `__SHIFT` with its matching `__MASK` to understand the packed register layout.
