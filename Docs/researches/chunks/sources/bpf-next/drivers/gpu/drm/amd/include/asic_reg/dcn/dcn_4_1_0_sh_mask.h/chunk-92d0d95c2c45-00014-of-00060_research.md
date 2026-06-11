## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible region covers DisplayPort (`DP1`, `DP2`) and digital encoder/HDMI/HDCP/TMDS (`DIG1`, partial `DIG2`) register fields.

Important symbol pattern:

- `*_SHIFT` gives the bit offset for a hardware register field.
- `*_MASK` gives the bit mask for the same field, usually a 32-bit literal with `L` suffix.
- Prefixes identify repeated hardware instances:
  - `DP1_...`, `DP2_...`: DisplayPort link/stream/secondary-data packet controls.
  - `DIG1_...`, `DIG2_...`: digital encoder front end/back end, HDMI packet generation, TMDS, HDCP blocks.

Major visible register groups:

- DP secondary packet and metadata control:
  - `DP*_DP_SEC_CNTL*`
  - `DP*_DP_GSP8_CNTL` through `DP*_DP_GSP11_CNTL`
  - `DP*_DP_GSP_EN_DB_STATUS`
  - `DP*_DP_SEC_METADATA_TRANSMISSION`
- DisplayPort link, timing, and PHY controls:
  - `DP2_DP_LINK_CNTL`
  - `DP2_DP_PIXEL_FORMAT`
  - `DP2_DP_VID_TIMING`, `DP2_DP_VID_M`, `DP2_DP_VID_N`
  - `DP2_DP_DPHY_*`
  - `DP2_DP_TU_CNTL`
  - `DP2_DP_MSA_TIMING_PARAM*`
- Multi-stream / MSO / MSE controls:
  - `DP*_DP_MSO_CNTL*`
  - `DP2_DP_MSE_*`
- ALPM and auxless ALPM power-management controls:
  - `DP*_DP_ALPM_CNTL`
  - `DP*_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`
- HDMI packet generation and audio clock recovery:
  - `DIG*_HDMI_CONTROL`
  - `DIG*_HDMI_METADATA_PACKET_CONTROL`
  - `DIG*_HDMI_GENERIC_PACKET_CONTROL*`
  - `DIG*_HDMI_ACR_*`
- HDCP 1.x-oriented control/status/local data:
  - `DIG1_HDCP_INT_CONTROL`
  - `DIG1_HDCP_LINK0_STATUS`, `DIG1_HDCP_LINK1_STATUS`
  - `DIG1_HDCP_I2C_*`
  - `DIG1_HDCP_RECV_PORT_LOCAL_DATA*`
- TMDS encoder controls:
  - `DIG1_TMDS_*`

Dependencies are implicit: consumers need matching register address definitions from adjacent AMD ASIC register headers and helper macros/functions that combine masks and shifts for MMIO reads/writes. This file supplies ABI-relevant hardware layout constants; it does not include type declarations, functions, or validation.

Integration role: AMDGPU display code uses these constants to program DCN display hardware registers for DP/HDMI stream enablement, metadata/infoframe scheduling, HDCP status handling, DisplayPort PHY training, FIFO behavior, power-management sequencing, and packet double-buffer state. The repeated `DP1`/`DP2` and `DIG1`/`DIG2` blocks indicate per-link/per-encoder register instances with mostly identical bit layouts.

Risks:

- Mask/shift mismatches would cause silent hardware misprogramming.
- Many fields represent status, pending, clear, ack, or interrupt bits; write semantics are likely hardware-specific and cannot be inferred from this header alone.
- The chunk begins mid-definition and ends mid-`DIG2_HDMI_GENERIC_PACKET_CONTROL0`, so surrounding include guards, full file generation metadata, and remaining fields are unavailable.
- Similar-looking DP/DIG instance blocks make copy/paste errors hard to spot manually.

Study notes:

- Treat this as a hardware contract, not business logic.
- Read symbols by decomposing prefix/register/field, e.g. `DP2_DP_SEC_CNTL2__DP_SEC_GSP5_SEND_MASK`.
- For driver changes, cross-check the selected instance prefix (`DP1` vs `DP2`, `DIG1` vs `DIG2`) and pair every field write with the correct mask/shift.
- For debugging, status fields such as `*_PENDING`, `*_ACTIVE`, `*_DEADLINE_MISSED`, `*_ERROR`, and `*_INT` are likely useful probes, but behavior requires the matching register spec or consuming code.
