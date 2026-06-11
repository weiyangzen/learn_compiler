## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

- Purpose: bitfield definition header for DCN 2.1 display registers. This chunk is a late-file slice containing `__SHIFT` and `*_MASK` macros for DisplayPort secondary-data/audio/MST controls plus DIG/HDMI/AFMT blocks. It is data-only and encodes the hardware register layout used elsewhere by the driver.

- Visible coverage: the chunk spans the end of `DP2_*`, then full register-mask groups for `DIG3_*`, `DP3_*`, and the beginning of `DIG4_*`. `addressBlock` comments split hardware sub-blocks such as `dce_dc_dio_dig3_dispdec`, `dce_dc_dio_dp3_dispdec`, and `dce_dc_dio_dig4_dispdec`.

- Important symbols/configuration:
  - `DP2_DP_SEC_*` and `DP3_DP_SEC_*`: secondary packet framing, audio `N/M`, metadata transmission, GSP/ASP/ATP/AIP/ACM enables, collision/audio-mute status, per-GSP line numbers, and send-pending/deadline bits.
  - `DP2/DP3_DP_MSE_*`: MST payload scheduling and rate control (`MSE_RATE_CNTL`, `MSE_SAT*`, `MSE_LINK_TIMING`, `MSE_MISC_CNTL`), including status/readback mirrors.
  - `DP2/DP3_DP_DSC_*`: Display Stream Compression mode, slice width, and bytes-per-pixel fields.
  - `DP3_DP_LINK_*`, `DP3_DP_VID_*`, `DP3_DP_DPHY_*`: link state, pixel format, stream enable, framing, PHY training/scrambling/CRC/PRBS/FEC, and fast-training state.
  - `DIG3_*` and `DIG4_*`: front-end/back-end DIG routing, test patterns, FIFO/CRC, lane enable, TMDS controls, HDMI packet generators, deep-color/scrambling, ACR, generic packets, metadata engine, and AFMT audio/infoframe/60958 state.

- Dependencies: these macros are only useful together with register address definitions and register read/modify/write helpers not shown in the chunk. The naming convention implies callers build values by masking/shifting fields into MMIO registers; readback/status registers mirror many control registers.

- Integration role: this header is effectively an ABI boundary between AMD display driver code and DCN 2.1 hardware. Higher-level link-training, MST scheduling, HDMI infoframe/audio setup, DSC enablement, and metadata packet logic depend on these constants being exact.

- Risks:
  - Very high copy/paste density across `DP2` vs `DP3` and `DIG3` vs `DIG4`; drift between blocks is easy to introduce and hard to review.
  - Small field-width mistakes would silently program wrong hardware bits; there is no type safety.
  - Some registers mix control, pending, ack, and status bits in one word, so incorrect write paths could accidentally clear or trigger hardware state.
  - The chunk begins and ends mid-stream, so any local analysis should avoid assuming completeness of adjacent blocks.

- Study notes:
  - Read each register as a paired schema: `FIELD__SHIFT` gives bit position, `FIELD_MASK` gives width/location.
  - The repeated block structure suggests per-instance replication of the same IP: learn one `DPx` or `DIGx` family, then compare prefixes only.
  - Status/readback registers (`*_READBACK`, `*_STATUS`, `*_PENDING`, `*_ACK`) are worth tracing first in driver code because they reveal sequencing rules for link training, double-buffering, and packet submission.
