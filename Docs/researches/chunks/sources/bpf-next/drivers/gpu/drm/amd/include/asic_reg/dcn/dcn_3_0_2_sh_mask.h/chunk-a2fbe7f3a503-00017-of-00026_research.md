## Partial file: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

**Purpose**
This chunk is an auto-generated-style register bitfield header for AMD display controller hardware. It defines `__SHIFT` and `__MASK` macros for MMIO register fields, grouped by hardware address block comments such as `dce_dc_dio_dp3_dispdec`, `dce_dc_dio_dig4_vpg_vpg_dispdec`, and `dce_dc_dio_dig4_afmt_afmt_dispdec`. The visible slice covers HDMI/TMDS/DIG, DisplayPort, packet generator, audio formatter, and metadata engine registers for DIG/DP instances 3 and 4.

**Important symbols / configuration**
- The file uses a strict naming scheme: `<BLOCK>_<REGISTER>__<FIELD>__SHIFT` and `...__MASK`.
- `DIG3_*` and `DIG4_*` sections expose HDMI/TMDS/DIG encoder controls:
  - Generic packet scheduling and immediate send state: `DIGx_HDMI_GENERIC_PACKET_CONTROL0/5/6/10`.
  - HDMI global control and double-buffer state: `DIGx_HDMI_GC`, `DIGx_HDMI_DB_CONTROL`.
  - HDMI audio clocking and ACR values: `DIGx_AFMT_CNTL`, `DIGx_HDMI_ACR_*`, `DIGx_HDMI_ACR_STATUS_*`.
  - Backend/frontend/lane enable and force-disable: `DIGx_DIG_BE_CNTL`, `DIG4_DIG_FE_CNTL`, `DIGx_DIG_LANE_ENABLE`, `DIGx_FORCE_DIG_DISABLE`.
  - TMDS test/configuration path: `DIGx_TMDS_*`.
- `DP3_*` and `DP4_*` sections define DisplayPort stream/link programming:
  - Link state and stream enable: `DPx_DP_LINK_CNTL`, `DPx_DP_VID_STREAM_CNTL`.
  - Pixel encoding/depth and MSA formatting: `DPx_DP_PIXEL_FORMAT`, `DPx_DP_MSA_*`.
  - Transport timing and M/N generation: `DPx_DP_VID_TIMING`, `DPx_DP_VID_N`, `DPx_DP_VID_M`.
  - DPHY training/test/CRC/scrambling/FEC knobs: `DPx_DP_DPHY_*`, `DPx_DP_DPHY_FAST_TRAINING*`.
  - Secondary-data packet control: `DPx_DP_SEC_CNTL*`, `DPx_DP_GSP8/9/10/11_CNTL`, `DPx_DP_SEC_METADATA_TRANSMISSION`.
  - MST/MSE/DSC/ALPM state: `DPx_DP_MSE_*`, `DPx_DP_DSC_*`, `DPx_DP_ALPM_CNTL`.
  - DP double buffering: `DP3_DP_DB_CNTL`.
- `VPG4_*` defines a packet generator interface for generic packets, ISRC, MPEG info, frame/immediate update, conflict status, and memory power.
- `AFMT4_*` defines audio formatter state for HDMI/DP audio packets, IEC 60958 channel status, CRC/test ramps, infoframes, source select, and memory power.
- `DME4_*` defines metadata engine enable, stream type, requestor ID, and double-buffer/power state.

**Dependencies**
- No function bodies or includes are visible here; this slice only exports preprocessor constants.
- The practical dependency is on register read/modify/write code elsewhere that combines these shifts/masks with register addresses. The `addressBlock:` comments are the main integration clues in the visible code.

**Integration role**
- This header is a hardware contract layer between display driver logic and ASIC register layout.
- The repeated DIG3/DIG4 and DP3/DP4 blocks show per-instance replication: same logical controls, separate register namespaces for different encoder/link instances.
- The VPG/AFMT/DME blocks sit beside DIG/DP blocks, indicating the display pipeline composition: packet generation, audio formatting, metadata injection, then encoder/link transmission.

**Risks**
- This chunk begins mid-definition (`ROL5__...`), so it is a partial view and not self-validating.
- Because these are raw bit positions/masks, off-by-one or wrong-instance use would silently program the wrong hardware field.
- The many `*_PENDING`, `*_TAKEN`, `*_LOCK`, and `*_DISABLE` fields indicate heavy use of double-buffered or handshake-style register updates; callers must respect those semantics.
- DIG3/DIG4 and DP3/DP4 blocks are nearly mirrored, which makes copy/paste mistakes across instances a real maintenance hazard.
- Some fields encode packed multi-bit values while others are single-bit enables; misuse of mask vs shift conventions would corrupt composite register writes.

**Study notes**
- Read by block, not linearly: `DIGx` HDMI/TMDS first, then `DPx`, then helper blocks `VPG4`, `AFMT4`, `DME4`.
- The most informative fields for behavior are the status/handshake flags: `*_PENDING`, `*_TAKEN`, `*_SEND_PENDING`, `*_DEADLINE_MISSED`, `*_LOCK`, `*_CONFLICT_OCCURED`.
- The strongest architectural signal in this slice is that DP support includes advanced features beyond basic stream output: FEC, MST/MSE slot allocation, DSC, metadata packets, GSP0-11 scheduling, and ALPM.
- Since only masks/shifts are present, pair this header later with register address definitions and the call sites that assemble register values.
