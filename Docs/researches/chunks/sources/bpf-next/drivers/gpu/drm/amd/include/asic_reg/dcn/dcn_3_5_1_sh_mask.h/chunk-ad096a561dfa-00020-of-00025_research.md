## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register bitfield header. It defines `#define` constants for register field shifts and masks, used by DRM AMD display code to compose, update, and decode memory-mapped hardware registers. The view is partial: it begins mid-definition and ends mid-symbol, so file guards, includes, generation comments, and surrounding register families are not visible.

Important visible symbol groups:

- `DP_SYM32_ENC3_*`: DisplayPort symbol encoder 3 controls for secondary data packets, audio SDP, metadata packets, video stream control, CRC, memory power, and spare bits.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7..14`: repeated Generic Secondary Packet controls with fields for continuous transmission, one-shot trigger, double buffering, payload size, SOF reference, pending/deadline status, and transmission line number.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_AUDIO_CONTROL0/1`: enables and status for ASP/ATP/AIP/ACM/ISRC audio packet behavior, ATP version number, mute control/status, and audio sample packet concatenation limits.
- `DP_SYM32_ENC3_DP_SYM32_ENC_VID_*`: video MSA/VBID/stream/panel replay/CRC controls and CRC result/status fields.
- `MPCC0..MPCC3_*`: Multi-Plane Composition Controller register fields for top/bottom source selection, OPP binding, blend mode, alpha/gain, stereo mode, update lock state, background color channels, OGAM memory power, and idle/busy/disabled status.
- `MPCC_OGAM0..3_*`: output gamma and gamut-remap fields, including OGAM mode/select/current state, LUT index/data/control, RAMA/RAMB piecewise-linear region programming, per-channel start/end/slope/base/offset fields, and matrix coefficient fields for gamut remap banks `A` and `B`.

Dependencies are implicit preprocessor consumers: driver code likely includes this with matching address headers and register-access macros that expect paired `__SHIFT` and `_MASK` names. The constants are plain integer literals with `L` suffix, so they are intended for C preprocessor/register macros rather than typed enums or structs.

Integration role: this file is ABI-adjacent hardware interface data. The values encode the hardware register layout for DCN 3.5.1; display driver logic relies on them to avoid hard-coded bit operations. The repeated indexed blocks suggest code can share register programming logic across MPCC instances, OGAM instances, GSP slots, and DP encoder instances by selecting the appropriate macro prefix.

Risks and gotchas:

- Any incorrect shift/mask silently programs the wrong hardware bits; this can affect display enablement, audio packets, CRC validation, color management, or power state.
- Many fields are packed into shared 32-bit registers, so callers must preserve unrelated bits when writing masked fields.
- Several fields are status or pending bits, not only controls, such as `*_PENDING`, `*_STATUS`, `MPCC_BUSY`, and `*_CURRENT`; write/read semantics must come from the register specification or consuming code.
- The chunk shows heavy repetition across instances. Manual edits would be error-prone; changes should come from the same register-generation source as the rest of the ASIC headers.
- Since the chunk is truncated, do not assume the full instance range or that all corresponding address definitions are present here.

Study notes: learn the naming pattern first: `BLOCK_REGISTER__FIELD__SHIFT` gives the bit offset, and `BLOCK_REGISTER__FIELD_MASK` gives the bit mask. For example, `MPCC0_MPCC_CONTROL__MPCC_GLOBAL_ALPHA__SHIFT` is `0x10` and its mask is `0x00FF0000L`, so the field occupies bits 16-23. The OGAM RAMA/RAMB region macros repeat a compact table layout: each register generally packs LUT offset in low bits and segment count in upper bits for pairs of regions.
