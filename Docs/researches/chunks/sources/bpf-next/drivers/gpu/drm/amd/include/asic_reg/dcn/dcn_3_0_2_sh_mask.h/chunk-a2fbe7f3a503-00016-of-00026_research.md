## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a generated-style bitfield definition header for AMD DCN 3.0.2 display hardware. It does not define behavior; it defines `__SHIFT` and `__MASK` constants used to pack/unpack MMIO register fields for display pipeline blocks. In this partial view, the visible coverage is mainly instance `2` and `3` of display output blocks.

Purpose and integration role:
- Encodes register field layouts for per-output hardware blocks: `VPG2/3`, `AFMT2/3`, `DME2/3`, `DIG2/3`, and `DP2`.
- Supports driver code that programs HDMI/DP packet generation, audio formatting, metadata transport, power states, TMDS/DIG front/back-end routing, CRC/test modes, and DisplayPort link/secondary-data behavior.
- This header is only the field-schema layer; actual register addresses are not shown here and are likely supplied by companion offset/index headers.

Important symbols and configuration clusters:
- `VPG2_*` and `VPG3_*`: generic packet generator controls, especially `*_GSP_FRAME_UPDATE_CTRL`, `*_GSP_IMMEDIATE_UPDATE_CTRL`, `*_GENERIC_STATUS`, `*_ISRC1_2_*`, and `*_MPEG_INFO*`.
  - Key pattern: per-packet `FRAME_UPDATE`, `IMMEDIATE_UPDATE`, and corresponding `*_PENDING` bits for 15 generic packets.
- `AFMT2_*` and `AFMT3_*`: audio formatter/HDMI audio infoframe and IEC60958 channel-status fields.
  - Notable groups: `AFMT_AUDIO_PACKET_CONTROL*`, `AFMT_AUDIO_INFO*`, `AFMT_60958_*`, `AFMT_AUDIO_CRC_*`, `AFMT_MEM_PWR`.
- `DME2_*` and `DME3_*`: metadata engine enable, double-buffer handshake, and memory power control via `DME_CONTROL` and `DME_MEMORY_CONTROL`.
- `DIG2_*` and `DIG3_*`: digital encoder front-end/back-end and HDMI/TMDS control.
  - Visible areas include `DIG_FE_CNTL`, `DIG_OUTPUT_CRC_*`, `DIG_FIFO_STATUS`, `HDMI_*`, `HDMI_GENERIC_PACKET_CONTROL*`, `HDMI_DB_CONTROL`, `DIG_BE_*`, `TMDS_*`, `DIG_LANE_ENABLE`, `FORCE_DIG_DISABLE`.
- `DP2_*`: DisplayPort output/link configuration and secondary-data transport.
  - Major groups: `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_VID_*`, `DP_DPHY_*`, `DP_SEC_CNTL*`, `DP_MSE_*`, `DP_MSO_*`, `DP_DSC_*`, `DP_ALPM_CNTL`, `DP_GSP8/9/10/11_CNTL`, `DP_DB_CNTL`.

Dependencies:
- Intended to be consumed by register programming code plus bitfield helper macros/functions.
- Depends conceptually on companion register-address headers; this file alone cannot identify which MMIO address to touch.
- Naming strongly suggests auto-generated synchronization with ASIC register specs, so downstream code should treat these constants as ABI-like hardware contract data.

Risks:
- High blast radius for mistakes: a wrong `SHIFT`/`MASK` silently misprograms hardware.
- Repetition across instances (`2` vs `3`) increases risk of using the wrong block’s constants in driver code.
- Many controls are handshake-sensitive: `DB_PENDING`, `DB_TAKEN`, `SEND_PENDING`, `DEADLINE_MISSED`, `*_LOCK`, `*_CONFLICT_*`. Misuse can cause lost updates or packet timing failures.
- This chunk is partial and starts/ends mid-definition, so it should not be treated as a complete view of the header.
- Field names preserve hardware-spec spelling, including typo-like names such as `CONFLICT_OCCURED`; callers must use exact identifiers.

Study notes:
- The naming convention is consistent: `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `__MASK`.
- Address-block comments are the fastest way to navigate the file: they segment VPG, AFMT, DME, DIG, and DP sub-blocks.
- `DIG2`/`DIG3` and `AFMT2`/`AFMT3` are near-identical templates, indicating replicated hardware lanes/encoders.
- `DP2_DP_SEC_*`, `DP2_DP_GSP*_*`, and HDMI generic packet controls are the most relevant groups for secondary-packet scheduling and metadata transport.
- `*_MEM_PWR`, `*_LIGHT_SLEEP_*`, and `*_PWR_STATE` fields show that power gating/light-sleep control is exposed at sub-block granularity.
