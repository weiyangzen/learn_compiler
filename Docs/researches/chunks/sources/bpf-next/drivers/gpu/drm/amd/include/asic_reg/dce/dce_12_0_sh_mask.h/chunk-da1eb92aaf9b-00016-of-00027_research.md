`sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h` is a generated-style bitfield header for AMD DCE 12.0 display hardware. This chunk is a partial view centered on digital display encoder, HDMI/TMDS audio-video formatting, and DisplayPort link/secondary-packet control. It does not define executable logic; it defines `__SHIFT` and `__MASK` constants that other driver code will use to compose and decode MMIO register values.

**Purpose**
- Provides bit positions and masks for register fields under visible address blocks such as `dce_dc_dp0_dispdec`, `dce_dc_dig1_dispdec`, `dce_dc_dp1_dispdec`, and `dce_dc_dig2_dispdec`.
- Encodes hardware control surfaces for:
  - `DIGx_*`: digital encoder FE/BE control, test patterns, FIFO state, lane enable, CRC.
  - `HDMI_*` / `TMDS_*`: HDMI control/status, ACR, infoframes, generic packets, TMDS sync/control characters.
  - `AFMT_*`: audio/infoframe metadata, IEC 60958 channel status, ISRC, CRC, ramp/test controls.
  - `DPx_*`: DisplayPort link, pixel format, MSA, stream timing, DPHY training/scrambling/CRC, secondary packet framing, MSE.

**Important symbols/configuration**
- Repeated `DIG0`, `DIG1`, `DIG2` macro families expose near-identical register field layouts per encoder instance.
- Repeated `DP0`, `DP1` families do the same for DisplayPort instances.
- Representative control groups visible here:
  - `DIGx_DIG_FE_CNTL`, `DIGx_DIG_BE_CNTL`, `DIGx_DIG_BE_EN_CNTL`: source select, start/enable, mode, HPD selection.
  - `DIGx_HDMI_CONTROL`, `DIGx_HDMI_STATUS`, `DIGx_HDMI_*_PACKET_CONTROL`, `DIGx_HDMI_INFOFRAME_CONTROL*`: HDMI packet generation and deep-color/scrambling knobs.
  - `DIGx_AFMT_AUDIO_PACKET_CONTROL*`, `DIGx_AFMT_AUDIO_INFO*`, `DIGx_AFMT_60958_*`, `DIGx_AFMT_ISRC*`, `DIGx_AFMT_GENERIC_*`: audio transport and metadata layout.
  - `DPx_DP_LINK_CNTL`, `DPx_DP_PIXEL_FORMAT`, `DPx_DP_VID_*`, `DPx_DP_DPHY_*`, `DPx_DP_SEC_*`, `DPx_DP_MSE_*`: core DP link/stream configuration, diagnostics, MST/MSE scheduling.
- The header follows a strict convention: every field usually has both `__SHIFT` and `__MASK`, which downstream code can combine for read-modify-write operations.

**Dependencies and integration role**
- This header is dependency-light by itself: only preprocessor constants are exposed.
- It is only useful together with matching register address definitions and register access helpers, which are not shown in this chunk.
- Integration-wise, this file is part of the hardware programming surface for AMD DRM display code. Any code that configures HDMI infoframes, DP training, AFMT audio packets, TMDS patterns, or CRC/test paths will likely depend on these constants for exact bit placement.

**Risks**
- No type safety or semantic guardrails: incorrect use of `SHIFT`/`MASK` can silently program wrong hardware bits.
- Heavy repetition across `DIG0`/`DIG1`/`DIG2` and `DP0`/`DP1` increases the cost of auditing for copy-generation mistakes.
- This chunk begins and ends mid-definition set, so consumers studying only this excerpt can miss companion fields or address macros.
- Names are descriptive but dense; confusion between similarly named controls such as packet send/cont/update/ack/status fields is an easy source of bugs.

**Study notes**
- Read by subsystem, not linearly:
  - Start with `DIGx_DIG_FE_CNTL` / `DIGx_DIG_BE_CNTL` to understand encoder routing.
  - Then `HDMI_*` and `TMDS_*` for HDMI/TMDS transport behavior.
  - Then `AFMT_*` for audio/infoframe payload construction.
  - Then `DPx_*` for DisplayPort link, DPHY, and secondary packet scheduling.
- Treat `DIG1`/`DIG2` and `DP1` as instance clones of earlier `DIG0`/`DP0` layouts unless a field naming difference is visible.
- For implementation work, these macros are most useful when paired with code that packs values as `(value << FIELD__SHIFT) & FIELD__MASK` and decodes status with `reg & FIELD__MASK`.
