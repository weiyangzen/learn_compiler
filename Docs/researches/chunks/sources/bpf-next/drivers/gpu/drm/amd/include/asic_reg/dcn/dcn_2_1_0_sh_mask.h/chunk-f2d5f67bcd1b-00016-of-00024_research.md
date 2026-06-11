## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

Partial header chunk defining `__SHIFT` and `_MASK` macros for DCN 2.1.0 display/audio MMIO fields. This slice is heavily focused on digital output blocks for `DIG1`/`DIG2` and DisplayPort engines `DP1`/`DP2`. It is data-only: no functions, control flow, or structs, just bitfield encodings used by register programming code elsewhere.

- **Purpose**
  - Encodes per-register field positions and masks for HDMI, TMDS, AFMT audio/infoframe, metadata, DIG front/back-end control, and DP link/secondary-packet logic.
  - Supports low-level read/modify/write register programming without hardcoded bit literals in driver logic.
  - The repeated `DIG1`/`DIG2` and `DP1`/`DP2` blocks suggest generated per-instance register metadata rather than hand-maintained logic.

- **Important symbols / configuration visible in this chunk**
  - `DIG{1,2}_AFMT_ISRC1_*`, `AFMT_ISRC2_*`: ISRC / UPC-EAN payload bytes split into 8-bit fields across many registers.
  - `DIG{1,2}_AFMT_GENERIC_HDR`, `AFMT_GENERIC_0..7`: generic packet header and 32-byte payload staging.
  - `DIG{1,2}_HDMI_GENERIC_PACKET_CONTROL*`, `HDMI_INFOFRAME_CONTROL*`, `HDMI_VBI_PACKET_CONTROL`, `HDMI_ACR_*`, `HDMI_DB_CONTROL`: HDMI packet scheduling, line placement, ACR audio clock regeneration, and double-buffer handoff.
  - `DIG{1,2}_DME_CONTROL`: metadata engine enable, stream type, requestor ID, and DB state.
  - `DIG{1,2}_AFMT_AUDIO_INFO*`, `AFMT_60958_*`, `AFMT_AUDIO_PACKET_CONTROL*`, `AFMT_AUDIO_CRC_*`, `AFMT_STATUS`, `AFMT_CNTL`: audio infoframe contents, IEC 60958 channel status, packet send/test controls, CRC support, and enable/overflow state.
  - `DIG{1,2}_DIG_FE_CNTL`, `DIG_BE_CNTL`, `DIG_BE_EN_CNTL`, `DIG_LANE_ENABLE`, `FORCE_DIG_DISABLE`: front-end source selection, backend mode, enable sequencing, lane gating, and forced disable.
  - `DIG{1,2}_TMDS_*`: TMDS sync/control characters, DC balancer, feedback/pattern generation, and channel modulation knobs.
  - `DP{1,2}_DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_VID_STREAM_CNTL`, `DP_VID_TIMING`, `DP_VID_M/N`: main link/video stream enable and M/N timing generator configuration.
  - `DP{1,2}_DP_DPHY_*`: PHY training pattern, FEC, scrambler, PRBS, 8b/10b, CRC, fast-training, and BS/scrambler swap controls.
  - `DP{1,2}_DP_SEC_*`, `DP_MSE_*`, `DP_DSC_*`, `DP_SEC_METADATA_TRANSMISSION`, `DP_ALPM_CNTL`: secondary data packet enables, MST/MSE slot allocation, DSC parameters, metadata packet timing, and low-power link state requests.

- **Dependencies / integration role**
  - This header depends on external register-address definitions and helper macros/functions that apply `SHIFT`/`MASK` pairs during MMIO programming.
  - Integration is by naming convention: driver code can write fields like `value = (x << ...__SHIFT) & ..._MASK`.
  - DIG and DP instance duplication means callers must select the correct block (`DIG1` vs `DIG2`, `DP1` vs `DP2`) matching the hardware pipeline.

- **Risks**
  - Bitfield misuse is easy: wrong instance prefix or mixing a `SHIFT` from one field with another field’s mask will silently program the wrong bits.
  - Many controls are handshake-based (`*_PENDING`, `*_TAKEN`, `*_ACK`, `*_LOCK`, `*_DISABLE`); callers must respect update sequencing or hardware state may lag requested configuration.
  - The file is repetitive and likely generated, so manual edits are risky and unlikely to be the right fix location.
  - Audio/metadata packet fields are byte-packed; endianness and payload ordering must be handled exactly by callers.

- **Study notes**
  - Read this as a register dictionary, not logic. Group symbols by subsystem first: `AFMT`, `HDMI`, `TMDS`, `DIG`, `DP_DPHY`, `DP_SEC`, `DP_MSE`, `DP_DSC`.
  - `_SHIFT` gives bit position; `_MASK` gives the raw field mask in register space.
  - The most operationally interesting fields in this chunk are the state/handshake bits (`*_PENDING`, `*_STATUS`, `*_ACK`, `*_COMPLETE`, `*_MISS*`, `*_OVERFLOW*`) because they expose runtime sequencing and failure modes.
  - The visible symmetry between `DIG1`/`DIG2` and `DP1`/`DP2` is a useful map: once one block is understood, the companion block is mostly the same register model with a different hardware instance.
