## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 3.1.2 display hardware. It defines `__SHIFT` and `_MASK` macros for MMIO register fields, not executable logic. The visible portion covers several address blocks: late `DP1_*` secondary-packet controls, full-ish `DIG1_*` HDMI/TMDS/DIG controls, large `DP2_*` DisplayPort link/secondary-stream/MSO/DSC controls, full-ish `DIG2_*`, and the start of `DP3_*`.

Important symbols and configuration groups:
- Secondary packet / SDP control: `DP{1,2}_DP_SEC_CNTL*`, `DP{1,2}_DP_GSP8..11_CNTL`, `DP{1,2}_DP_GSP_EN_DB_STATUS`. These expose enable/send/pending/deadline/line-number controls for GSP packets, audio-related sideband packets, metadata packets, and DB update status.
- Double-buffer / update flow: `DP{1,2}_DP_DB_CNTL`, `DIG{1,2}_HDMI_DB_CONTROL`, plus many `*_EN_DB_PENDING` and `*_EN_DB_DISABLE` fields. These indicate hardware stages where packet/control changes latch on frame or vupdate boundaries.
- HDMI/DIG pipeline: `DIG{1,2}_DIG_FE_CNTL`, `DIG{1,2}_DIG_BE_CNTL`, `DIG{1,2}_HDMI_*`, `DIG{1,2}_TMDS_*`, `DIG{1,2}_AFMT_CNTL`. These cover frontend/backend enablement, source selection, Dolby Vision metadata flags, HDMI audio/video/infoframe/generic packet scheduling, ACR N/CTS programming, TMDS control characters, test patterns, FIFO status, and DC balancer controls.
- DP link/PHY/video timing: `DP2_*` and `DP3_*` include `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_VID_STREAM_CNTL`, `DP_VID_{N,M}`, `DP_LINK_FRAMING_CNTL`, `DP_DPHY_*`, `DP_MSA_*`, `DP_MSE_*`, `DP_MSO_*`, `DP_DSC_*`. This is the register surface for DisplayPort stream formatting, lane/PHY training, CRC/PRBS/testing, MST/MSE slot allocation, MSO secondary streams, and DSC slice configuration.

Dependencies and integration role:
- This header is a compile-time dependency for low-level AMD DRM display code that reads/writes hardware registers. The macros are meant to pair with register address headers and bitfield helper code elsewhere; this file only provides field layout metadata.
- The `addressBlock:` comments show integration boundaries between logical hardware blocks (`dce_dc_dio_dp2_dispdec`, `dce_dc_dio_dig2_dispdec`, etc.), which matters when matching the right register base to the right mask set.
- Repetition across instances (`DP1`/`DP2`/`DP3`, `DIG1`/`DIG2`) suggests the driver uses the same programming model for multiple pipes/encoders with per-instance register bases.

Risks:
- High risk of instance mixups: `DP1_*`, `DP2_*`, and `DP3_*` macros are structurally similar, so using the wrong instance macro can silently program the wrong field/register block.
- No type safety or validation: callers must combine `SHIFT` and `MASK` correctly and ensure values fit field widths.
- DB/update semantics are easy to misuse: fields like `*_PENDING`, `*_TAKEN`, `*_TAKEN_CLR`, `*_SEND_PENDING`, `*_EN_DB_DISABLE` imply sequencing requirements that this header does not enforce.
- Generic packet control is especially error-prone because many near-identical fields exist for `GENERIC0..14`, each with send/cont/line/update-lock/immediate-send variants.
- This chunk is partial: `DP3_*` ends mid-block, so any conclusions about complete DP3 coverage should be avoided.

Study notes:
- The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit position; `REGISTER__FIELD_MASK` gives the bitmask. That pattern is enough to reconstruct field widths and pack/unpack values.
- `GSP`, `ASP`, `ATP`, `AIP`, `ACM`, `ISRC`, metadata, and PPS fields show that the DP blocks schedule multiple classes of sideband/secondary packets, often with per-line placement and “send in idle” behavior.
- `MSE`, `MSO`, and `DSC` fields in `DP2_*` indicate this generation supports advanced DP features beyond a basic SST link: slot allocation, multi-stream/secondary-stream enablement, and compressed transport setup.
- `DIG_FE` vs `DIG_BE` is a useful mental split: FE handles source/input formatting; BE handles output mode/link-side behavior.
- `HDMI_ACR_*` and `DP_SEC_AUD_*` are the key audio-timing programming surfaces visible in this chunk.
