## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

Partial view of an ASIC register-field definition header for AMD DCE 12.0 display blocks. This chunk is entirely preprocessor data: `#define` pairs of `__SHIFT` and `__MASK` constants used to pack/unpack MMIO register bitfields for several display-engine instances.

Purpose and structure:
- Encodes register layouts for repeated hardware instances: `DIG4`/`DP4`, `DIG5`/`DP5`, and the start of `DIG6`.
- `addressBlock:` comments mark logical IP blocks such as `dce_dc_dp4_dispdec`, `dce_dc_dig5_dispdec`, `dce_dc_dp5_dispdec`, and `dce_dc_dig6_dispdec`.
- Naming is systematic: `BLOCK_REGISTER__FIELD__SHIFT` and `BLOCK_REGISTER__FIELD_MASK`, enabling call sites to construct register values without hardcoded bit positions.

Important symbols/configuration visible here:
- HDMI audio/video transport fields:
  - `DIGx_HDMI_ACR_*` for audio clock regeneration (`CTS`, `N`, status).
  - `DIGx_HDMI_CONTROL`, `DIGx_HDMI_STATUS`, packet/infoframe/generic-packet controls.
  - `DIGx_AFMT_*` for audio formatter state, IEC 60958 channel status, audio infoframes, CRC, ramp/test controls, ISRC, AVI/MPEG/generic info payload bytes.
- DIG/TMDS path control:
  - `DIGx_DIG_FE_CNTL`, `DIGx_DIG_BE_CNTL`, `DIGx_DIG_BE_EN_CNTL`, `DIGx_DIG_LANE_ENABLE`, `DIGx_DIG_VERSION`.
  - `DIGx_TMDS_*` fields for sync/control characters, DC balancer, feedback path, pattern generation.
- DisplayPort transport/PHY:
  - `DPx_DP_LINK_CNTL`, `DPx_DP_PIXEL_FORMAT`, `DPx_DP_VID_*`, `DPx_DP_LINK_FRAMING_CNTL`.
  - `DPx_DP_DPHY_*` for training patterns, symbols, 8b/10b, PRBS, scrambler, CRC, fast training.
  - `DPx_DP_SEC_*` for secondary packet/audio timing and `DPx_DP_MSE_*` for MST slot allocation/rate control/status.

Dependencies and integration role:
- Depends on driver code elsewhere to provide register addresses and read/modify/write helpers; this file only supplies field metadata.
- Likely consumed by AMD DRM display programming paths that configure per-link instances (`DIG4` vs `DIG5`, `DP4` vs `DP5`) during HDMI/DP bring-up, audio setup, training, diagnostics, and MST scheduling.
- Repetition across instance numbers suggests generation from hardware register specs rather than handwritten maintenance.

Risks:
- High copy/paste/autogen surface: wrong instance selection (`DIG4` vs `DIG5`) would silently program the wrong block.
- Macros are raw constants with no type safety; mixing a `*_MASK` from one register with a `*_SHIFT` from another is easy.
- This chunk is incomplete: the `DIG6_TMDS_SYNC_CHAR_PATTERN_2_3` area is truncated, so no conclusion should be drawn about the file ending, include guards, or later blocks.
- ABI/tooling relevance is high despite no executable logic: these constants define the binary contract between driver code and display hardware.

Study notes:
- Read by register family, not linearly: HDMI/AFMT, then DIG/TMDS, then DP/DPHY/MST.
- The repeated per-instance layouts are useful for spotting which features are uniform across links.
- `__SHIFT`/`__MASK` pairs imply the usual kernel pattern of `(value << SHIFT) & MASK` for writes and `(reg & MASK) >> SHIFT` for reads.
