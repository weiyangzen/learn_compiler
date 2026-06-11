## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

Purpose: this chunk is a generated register-field mask/shift catalog for DCN 2.0 display blocks in the AMD DRM driver. It exposes `#define` pairs of the form `FOO__BAR__SHIFT` and `FOO__BAR_MASK` for programming MMIO registers in several per-instance blocks: TMDS/DIG, AFMT/HDMI audio-infoframe logic, and DP link/secondary-data-path logic.

Important symbols/configuration:
- `DIG3_*` and `DIG4_*` families describe digital encoder front-end/back-end, TMDS control, HDMI packet control, AFMT audio/infoframe state, metadata, CRC/test-pattern, FIFO, and lane-enable fields.
- `DP3_*` and `DP4_*` families describe DisplayPort link/video configuration, DPHY training/scrambling/CRC/FEC, MSA timing, MSE/MST slot allocation, secondary packet scheduling, DSC, ALPM, and double-buffer control.
- `addressBlock:` comments segment the macro space by hardware block, e.g. `dce_dc_dio_dp3_dispdec`, `dce_dc_dio_dig4_dispdec`, `dce_dc_dio_dp4_dispdec`.
- Repeated layouts across instances are explicit rather than abstracted: e.g. `DP3_DP_VID_STREAM_CNTL` mirrors `DP4_DP_VID_STREAM_CNTL`, and `DIG4_TMDS_*` mirrors the earlier `DIG3_TMDS_*` family.

Dependencies:
- This header only provides field metadata, not register addresses or accessors.
- Any consumer must combine these masks/shifts with corresponding register-offset definitions and read/modify/write helpers elsewhere.
- The `_L` suffix on masks shows these are constant literal bitmasks intended for C preprocessor use in low-level register programming.

Integration role:
- Serves as ABI-near hardware description for display pipeline programming.
- Used when building register values for HDMI/TMDS output enablement, DP training/FEC/CRC flows, audio packet generation, metadata/infoframe scheduling, and per-link timing/secondary-packet behavior.
- The per-instance naming (`DIG3`, `DIG4`, `DP3`, `DP4`) indicates driver code can target specific encoder/link instances without runtime field discovery.

Risks:
- Extremely repetition-heavy macro space makes wrong-instance use easy; mixing `DP3_*` with `DP4_*` or `DIG3_*` with `DIG4_*` would compile cleanly but program the wrong block.
- No type safety or composition helpers are present here; callers must manually pair `__SHIFT` with the matching `_MASK`.
- Some fields are dense status/control bitfields (`DP*_DP_SEC_CNTL2`, `DIG4_AFMT_VBI_PACKET_CONTROL1`, `DIG4_HDMI_GENERIC_PACKET_CONTROL0/5`), so partial updates are error-prone.
- Chunk ends mid-definition at `DIG5_DIG_FE_CNTL`, so this view is incomplete and should not be treated as full coverage of the header.

Study notes:
- Read this file as a hardware field map, not business logic.
- Group by subsystem for comprehension: TMDS/HDMI output, AFMT/audio/infoframes, DP transport, DP secondary data, DP MST/MSE, DSC/ALPM.
- The most integration-critical areas in this chunk are likely:
  - `DP*_DP_DPHY_*` for link training/test/CRC/FEC behavior.
  - `DP*_DP_SEC_CNTL*` and framing registers for SDP/audio/metadata scheduling.
  - `DIG4_HDMI_*` and `DIG4_AFMT_*` for HDMI packet/audio programming.
- Repetition across instances is useful for diff-based study: learn one `DP3_*` register family, then confirm the same bit layout is duplicated for `DP4_*`.
