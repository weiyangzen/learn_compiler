## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for DisplayPort/HDMI digital encoder, audio formatter, metadata, and generic packet blocks. There is no executable logic here; its purpose is to let driver code construct, extract, and update hardware register fields with stable symbolic names.

Important symbol groups visible:

- `DP4_DP_ALPM_CNTL`, `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL`, and `DP4_DP_GSP_EN_DB_STATUS`: DP4 link power-management and secondary generic stream packet controls, including send, pending, active, deadline-missed, line number, and double-buffer pending bits.
- `DIG4_*`: digital encoder 4 front-end/back-end, HDMI, TMDS, CRC, FIFO, packet, and test-pattern fields.
  - `DIG4_DIG_FE_CNTL` selects source, stereo sync, bypass/input pixel path, Dolby Vision enable/status, symbol clock, and TMDS encoding/color format.
  - `DIG4_HDMI_*` covers HDMI control/status, ACR packets, VBI packets, audio/infoframe/generic packet scheduling, AVMUTE/general control, double-buffer state, and ACR N/CTS values.
  - `DIG4_TMDS_*` covers TMDS sync/control characters, DC balancer, control-bit generation, feedback, and test patterns.
- `AFMT0_*` through `AFMT4_*`: repeated audio formatter register fields for five instances.
  - Includes HDMI audio packet limits, audio layout/channel enable, DP audio stream ID, IEC 60958 channel status fields, audio CRC, test ramp controls, FIFO/status bits, infoframe update/source, audio source select, and AFMT memory power state.
- `DME0_*` through `DME3_*`: metadata engine control and memory power fields.
  - `DME*_DME_CONTROL` exposes HUBP requestor ID, engine enable, stream type, metadata DB pending/taken/disable, and transmission missed/clear bits.
- `VPG0_*` through `VPG3_*`: video/generic packet blocks.
  - Generic packet indexed access uses byte lanes in `VPG*_VPG_GENERIC_PACKET_DATA`.
  - `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and `VPG*_VPG_GSP_IMMEDIATE_UPDATE_CTRL` define update and pending bits for generic packets 0-14.
  - Status, memory power, ISRC data access, and MPEG infoframe fields are also present.

Dependencies are implicit preprocessor usage by AMD DRM/DC register-access code. These constants are expected to be paired with register address headers and helper macros that shift/mask values during MMIO programming. The `L` suffix on masks makes them long integer constants, matching common kernel register macro style.

Integration role: this file is ABI/binary-tooling relevant because the numeric masks and shifts encode the hardware programming contract for DCN 3.1.5 display blocks. Driver code using these names depends on exact bit positions; generated register tables, debug tooling, and low-level display bring-up code may all consume these definitions.

Risks:

- The chunk starts mid-definition and ends mid-line, so file-level guards, includes, and neighboring register groups are not visible here.
- Repeated instance blocks (`AFMT0`-`AFMT4`, `DME0`-`DME3`, `VPG0`-`VPG3`) are highly mechanical; copy-generation errors would be hard to notice but could misprogram one pipeline instance.
- Some fields are status/ack/clear style bits, such as `*_ACK`, `*_CLR`, `*_PENDING`, and `*_TAKEN`. Driver writers must distinguish read-only status from write-one-to-clear or command bits using the hardware spec or surrounding driver code, not this header alone.
- Line-number and data fields use wide masks such as `0xFFFF0000L`, `0xFFFFFF00L`, and `0xFF000000L`; callers must shift values correctly and avoid truncation.

Study notes: read this as a register schema, not business logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Instance prefixes (`DIG4`, `AFMTn`, `DMEn`, `VPGn`) identify repeated display hardware blocks, while field names describe protocol functions: HDMI infoframes, generic packets, TMDS control, audio formatter state, and metadata transmission.
