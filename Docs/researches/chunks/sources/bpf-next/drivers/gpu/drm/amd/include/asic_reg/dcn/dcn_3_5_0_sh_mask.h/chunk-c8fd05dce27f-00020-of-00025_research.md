## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.0 register field header. It contains only C preprocessor `#define`s for bit shifts and masks used to pack, unpack, and test hardware MMIO register fields. No functions, types, control flow, includes, or build logic are visible here.

Important symbol groups visible:

- `DP_SYM32_ENC3_*`: DisplayPort Sym32 encoder 3 fields for SDP/GSP packet control, audio packet control, metadata packet timing, MSA/VBID control, video stream enable/status, panel replay optimization, video CRC result/status, memory power control, and spare register bits.
- `MPCC0_*` through `MPCC3_*`: Multi-Plane Composition Controller fields for top/bottom selection, OPP ID, blend mode, alpha/gain controls, stereoscopic mode, update lock status, background color components, OGAM memory power, and idle/busy/disabled status.
- `MPCC_OGAM0_*` through partial `MPCC_OGAM3_*`: Output gamma/gamut remap controls, LUT index/data/control, RAM A/B region programming, per-channel region starts/ends/slopes/bases/offsets, and gamut remap matrix coefficient fields.

Dependencies are implicit: these macros are meant to be consumed by AMDGPU/DCN register access code and paired with register address definitions from nearby ASIC register headers. The shift/mask pairs are the low-level contract between driver code and DCN 3.5.0 display hardware.

Integration role: this file supports hardware programming for display output composition and DisplayPort packet/video state. Code elsewhere can use the `__SHIFT` and `_MASK` constants to form register writes and decode readbacks without hardcoding bit positions.

Risks:

- The chunk starts and ends mid-definition area; the first visible line and final visible line are truncated partial views.
- These constants are hardware ABI-sensitive. A wrong mask or shift can silently corrupt display packet timing, blending, color management, power state, or CRC/status interpretation.
- The heavy repetition across numbered blocks makes copy/paste or generator errors hard to spot by inspection.
- Field names like `*_MASK_MASK` appear awkward but likely represent a field named `*_MASK`; avoid “cleaning up” names without checking generated naming rules.

Study notes:

- Treat this as source-of-truth register metadata, not hand-authored logic.
- When studying users of this header, look for macros/helpers that combine `FIELD << __SHIFT` with `_MASK`.
- The major visible hardware areas are DP secondary data packets/audio/video stream control, MPCC blending/composition, and OGAM/gamut color pipeline programming.
