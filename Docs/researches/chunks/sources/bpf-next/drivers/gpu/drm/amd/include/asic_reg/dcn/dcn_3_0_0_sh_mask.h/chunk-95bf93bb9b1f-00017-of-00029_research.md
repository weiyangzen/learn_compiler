## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

Partial auto-generated register-description header for AMD DCN 3.0.0 display hardware. This chunk is pure preprocessor data: `__SHIFT` and `__MASK` macros that define bitfield layouts for MMIO registers, organized by commented `addressBlock` groups.

Purpose and key symbols:
- `DP0_*` and `DP1_*` macros cover DisplayPort transmit/control state for two instances: video stream enable/status, MSA timing/colorimetry, MSE/MST slot allocation, DSC, ALPM, secondary-data packet framing, audio `N/M`, metadata packet scheduling, GSP packet control, DPHY training/FEC/CRC/scrambler/PRBS.
- `VPG1_*` and `VPG2_*` macros describe video packet generator state: generic packet byte access, frame/immediate update bits, pending bits, lock/conflict status, memory power, ISRC/MPEG payload access.
- `AFMT1_*` macros define audio formatter fields: HDMI/DP audio packet layout, IEC 60958 channel status words, audio infoframes, CRC/test ramp controls, source select, memory power.
- `DME1_*` exposes metadata engine enable/double-buffer/power state.
- `DIG1_*` covers the digital encoder frontend/backend and HDMI/TMDS path: source select, Dolby Vision metadata flags, output CRC/test patterns, FIFO status, HDMI infoframe/generic packet scheduling, ACR `N/CTS`, DB controls, lane enable, TMDS control and DC balancer.

Dependencies and integration role:
- This header depends on companion register-address headers and driver code that composes register values with these masks/shifts before MMIO writes.
- The repeated `DP0`/`DP1`, `VPG1`/`VPG2`, `DIG1`/`AFMT1` naming shows per-instance banking; callers must pair the right field macros with the matching register block base.
- The header is ABI/tooling-relevant because these constants encode the hardware contract exactly; any mismatch corrupts register programming.

Risks:
- Very high copy/paste hazard: many blocks are nearly identical across instances, so mixing `DP0_*` with `DP1_*` or `VPG1_*` with `VPG2_*` is easy.
- Several control registers have pending/ack/double-buffer bits (`*_DB_*`, `*_UPDATE_PENDING`, `*_SEND_PENDING`); incorrect sequencing can cause stale or missed packet programming.
- Multi-bit enable fields such as `DP*_DP_MSO_CNTL*`, `DIG1_HDMI_GENERIC_PACKET_CONTROL*`, and audio channel/status fields are dense and easy to mis-pack if code forgets to shift after masking.
- This chunk is declarative only; semantic meanings of enumerated values are not present here, so callers must get legal field values from other code/docs.

Study notes:
- Treat each block as a hardware sub-IP map: DP transmitter, VPG packet generator, AFMT audio formatter, DME metadata engine, DIG/HDMI/TMDS encoder.
- The most operationally important families in this chunk are the update/DB controls, packet send scheduling fields, and DP DPHY training/FEC controls.
- Because this is a partial chunk, visible coverage ends mid-`VPG2_VPG_ISRC1_2_DATA`; do not assume later instance blocks or enums from outside this excerpt.
