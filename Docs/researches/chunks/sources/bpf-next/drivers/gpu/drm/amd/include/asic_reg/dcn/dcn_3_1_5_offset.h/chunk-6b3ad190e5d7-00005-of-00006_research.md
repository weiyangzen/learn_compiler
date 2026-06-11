## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

Partial view of an AMD DCN 3.1.5 ASIC register-offset header. The visible code is entirely preprocessor definitions mapping named display-controller hardware registers to numeric offsets plus companion `_BASE_IDX` selectors. It is data/configuration source for low-level MMIO register access, not executable logic.

Purpose:
- Provides symbolic register names for AMD display hardware blocks: DIG/HDMI/TMDS, DP link encoders, AFMT audio formatter, DME, VPG, AUX, I2C/DDC, DIO/DCIO GPIO, UNIPHY, panel power sequencing, DSC, HPO, and perf monitors.
- Lets driver code use stable symbolic names such as `regDP3_DP_LINK_CNTL` or `regDSCC0_DSCC_CONFIG0` instead of hard-coded offsets.

Important symbols/configuration:
- Repeated register groups are indexed by hardware instance:
  - `regDP3_*`, `regDP4_*`: DisplayPort link/stream, DPHY, secondary packet, MST/MSE, DSC, ALPM, GSP registers.
  - `regDIG3_*`, `regDIG4_*`: digital encoder frontend/backend, HDMI packet/audio/control, TMDS, CRC/test-pattern/status registers.
  - `regAFMT0_*` through `regAFMT5_*`: audio formatter packet controls, IEC 60958 fields, audio info, CRC, ramp, memory power.
  - `regDME0_*` through `regDME5_*`: dynamic metadata engine control and memory control.
  - `regVPG0_*` through `regVPG4_*`: video packet generator generic/ISRC/MPEG packet access and status.
  - `regDP_AUX0_*` through `regDP_AUX4_*`: DisplayPort AUX channel control/status/data/PHY/GTC sync registers.
  - `regDSCC0_*` through `regDSCC2_*`, `regDSCCIF*`, `regDSC_TOP*`: Display Stream Compression config, PPS fields, error counters, buffers, top-level controls.
  - `regPWRSEQ0_*`, `regPWRSEQ1_*`: panel power sequencing, GPIO power sequence, backlight PWM.
  - `regDC_GPIO_*`, `regDC_I2C_*`, `regDIO_*`, `regDCIO_*`: display I/O control, DDC/I2C, GPIO, clock, link, scratch, interrupt, soft reset.
  - `regDCIO_UNIPHY[0-4]_UNIPHY_MACRO_CNTL_RESERVED*`: large reserved per-UNIPHY macro-control ranges.
- `_BASE_IDX` values are mostly `2` in the DIO/DCIO/DSC region; HPO and AFMT5/DME5 visible entries use `_BASE_IDX 3`. This likely selects a register aperture/base table used by AMD register access macros.
- Address-block comments document the hardware block and base address for each group, e.g. `dce_dc_dio_dp3_dispdec`, `dce_dc_dsc0_dispdec_dscc_dispdec`, `dce_dc_hpo_hpo_top_dispdec`.

Dependencies:
- No includes or code dependencies are visible in this chunk.
- Intended consumers are other AMDGPU/DC display headers or C source using register-access macros that concatenate/use `reg...` and `..._BASE_IDX` names.
- Correctness depends on matching generated offsets to the target ASIC register map.

Integration role:
- This header is ABI/binary-tooling relevant because the constants define exact MMIO register addresses used to program display hardware.
- It supports multiple display pipeline instances by exposing duplicated register layouts at different offsets.
- The DP/DIG/AFMT/VPG/DME groupings suggest encoder/audio/packet programming paths rely on these definitions during modeset, link training, HDMI/DP audio setup, metadata packet transmission, AUX/DDC access, DSC setup, and power sequencing.

Risks:
- A wrong offset or `_BASE_IDX` can direct MMIO reads/writes to the wrong hardware register, causing display bring-up failures, link training issues, corrupt audio/metadata packets, bad power sequencing, or hangs.
- The file is highly repetitive; manual edits are error-prone. Instance-to-instance offsets follow patterns, but visible gaps and reordered registers mean simple arithmetic assumptions are risky.
- The chunk starts mid-definition (`_HDMI_ACR_32_0_BASE_IDX 2`) and ends at a truncated comment (`// ad`), so surrounding guards, includes, generator metadata, and remaining register groups are not visible.
- Reserved UNIPHY macro-control registers are exposed as symbols; using them without bitfield documentation would be risky.

Study notes:
- Treat this as generated hardware-description data. Prefer tracing how `reg*` and `_BASE_IDX` symbols are consumed by AMDGPU register macros rather than reading it as logic.
- Learn the naming pattern: `reg<instance>_<block register>` plus `reg<same>_BASE_IDX`.
- Compare paired groups such as `DP3`/`DP4`, `DIG3`/`DIG4`, `AFMT0-5`, and `DSCC0-2` to understand replicated hardware instances.
- For debugging, the address-block comments are the best landmarks; they divide the flat macro list into functional hardware blocks.
