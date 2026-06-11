## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h` (chunk)

This chunk is a hardware register bitfield header for AMD DCE 12.0 display blocks. It defines only preprocessor constants, using the standard `__SHIFT` and `MASK` naming pattern for packing/extracting register fields. The visible portion covers the end of `DIG2` audio/HDMI/TMDS definitions, then `DP2`, `DIG3`, `DP3`, and the start of `DIG4`.

- **Purpose:** provide bit positions and masks for MMIO register programming. This is ABI-like hardware contract data: driver code can set/clear precise fields without hardcoding literals.
- **Important symbol families:** `DIGx_AFMT_*` for audio/infoframe/ISRC/IEC60958 state, `DIGx_HDMI_*` for HDMI packet/ACR/GC control, `DIGx_TMDS_*` and `DIGx_DIG_*` for digital output backend/frontend, and `DPx_DP_*` for DisplayPort link, stream, timing, PHY, secondary packets, and MSE/MST allocation.
- **Visible protocol/config coverage:**
  - `AFMT_ISRC*`, `AFMT_AVI_INFO*`, `AFMT_MPEG_INFO*`, `AFMT_GENERIC_*`: HDMI/DP sideband/infoframe payload construction.
  - `AFMT_AUDIO_INFO*`, `AFMT_60958_*`, `AFMT_AUDIO_PACKET_CONTROL*`, `AFMT_AUDIO_CRC_*`, `AFMT_STATUS`: audio metadata, channel status, test/CRC, enable/overflow state.
  - `HDMI_ACR_*`, `HDMI_VBI_PACKET_CONTROL`, `HDMI_INFOFRAME_CONTROL*`, `HDMI_GENERIC_PACKET_CONTROL*`, `HDMI_GC`: HDMI packet scheduling and clock regeneration control.
  - `DIG_FE/BE_*`, `DIG_LANE_ENABLE`, `TMDS_*`, `DIG_TEST_PATTERN`, `DIG_FIFO_STATUS`: output path selection, lane enables, TMDS formatting, test patterns, FIFO diagnostics.
  - `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_MSA_*`, `DP_VID_*`, `DP_DPHY_*`, `DP_SEC_*`, `DP_MSE_*`: DP link training, pixel encoding, M/N timing, PHY pattern/scrambler/CRC, audio secondary packets, MST slot allocation.
- **Structural pattern:** `DIG3` and `DIG4` largely repeat the same register-field schema as `DIG2`; `DP3` mirrors `DP2`. The instance prefix is the main differentiator, which matters when tracing per-pipe programming.
- **Dependencies/integration role:** this header has no code flow itself; it is meant to be consumed by low-level display register access code together with matching register-address headers. Callers will combine these macros with read/modify/write helpers.
- **Risks:** no type safety, heavy copy/paste surface across instances, and many fields are encoded enums whose meanings are not present here. Misusing the correct prefix (`DIG2` vs `DIG3`, `DP2` vs `DP3`) or writing wrong-width values will silently program the wrong hardware bits.
- **Chunk-specific limitations:** the chunk starts mid-definition and ends mid-line (`DIG4_HDMI_ACR_32_0`), so it is not sufficient for a complete inventory of the file or even the full `DIG4` block.
- **Study notes:** read by prefix family, not linearly. First group `AFMT`, `HDMI`, `DIG/TMDS`, and `DP`; then note repeated instance templates. For any field named `*_ACK`, `*_STATUS`, `*_ENABLE`, or `*_UPDATE`, verify the exact read/write semantics in consuming code rather than assuming them from the macro name alone.
