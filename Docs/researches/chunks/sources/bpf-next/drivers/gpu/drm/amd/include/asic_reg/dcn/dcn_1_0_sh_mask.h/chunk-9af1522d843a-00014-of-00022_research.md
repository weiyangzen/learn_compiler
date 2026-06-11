## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

This chunk is a pure register-bitfield definition header for AMD display hardware. It contains `__SHIFT` and `__MASK` macros for DCN 1.0 display pipeline blocks, especially DisplayPort (`DP1`, `DP2`) and digital output engines (`DIG2`, `DIG3`), plus AFMT/HDMI/TMDS sideband and audio packet machinery. The visible `addressBlock:` comments show the hardware partitioning, and the naming pattern `REGISTER__FIELD__SHIFT/MASK` indicates this header is meant to be consumed by MMIO/register programming code rather than compiled logic directly.

Important symbols in this chunk are grouped by hardware block:
- `DP1_*` and `DP2_*`: link training/status, pixel format, MSA timing/colorimetry, video stream control, DPHY training/scrambler/CRC/PRBS, secondary packet framing, MSE/MST slot allocation, DSC enable, and double-buffer / VBID overrides.
- `DIG2_*` and `DIG3_*`: front-end/back-end digital path control, output CRC/test patterns/FIFO status, HDMI control/status/ACR/infoframes/generic packets, TMDS control characters and balancer settings.
- `DIG2_AFMT_*` and `DIG3_AFMT_*`: audio packet control, IEC 60958 channel-status fields, ISRC/MPEG/audio infoframes, generic packet payload bytes, VBI packet update state, and AFMT clock/status controls.
- The chunk opens mid-stream with `DIG1_AFMT_VBI_PACKET_CONTROL1_*`, confirming the file enumerates repeated per-instance register layouts across multiple DIG/DP engines.

Dependencies and integration role are mechanical: these macros only become useful when paired with register-address definitions and the driver code that reads/writes the underlying registers. The duplicated block structure across `DP1`/`DP2` and `DIG2`/`DIG3` suggests the broader AMD DRM display code can program similar hardware instances by selecting the right per-engine register namespace. This header therefore forms part of the ABI between driver code and GPU display hardware.

Risks visible from the chunk:
- Heavy copy/replication across engine instances makes silent copy/paste mistakes plausible; one wrong prefix or mask would misprogram a different hardware block.
- Similar field names across DP and DIG blocks make instance confusion easy during maintenance.
- Everything is encoded as raw preprocessor constants, so there is no type safety or compile-time checking of field widths/overlap.
- The chunk is partial and begins/ends mid-definition, so any study should verify neighboring register families before drawing conclusions about completeness.

Study notes:
- Treat this as generated or table-derived hardware metadata, not business logic.
- Read by register family: link/training, video timing, secondary packets, HDMI packets, AFMT audio, then TMDS.
- The `__SHIFT`/`__MASK` pairs are the core pattern; downstream code likely uses them to pack/unpack bitfields with helper macros.
- Repetition across `DP1`/`DP2` and `DIG2`/`DIG3` is the main structural clue for understanding how the display driver scales one programming model across multiple output engines.
