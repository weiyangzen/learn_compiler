## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

This chunk is a generated register-offset header for AMD DCN 3.0.2 display hardware. It does not implement logic; it defines MMIO address constants and `*_BASE_IDX` metadata that driver code uses to program display blocks by symbolic name instead of hard-coded addresses.

- **Purpose**
  - Maps register names to offsets for multiple display engine blocks.
  - Encodes repeated per-instance layouts for display pipes, making pipe-local code select `OTG0`/`OTG1`/etc. or `DIG0`/`DIG1`/etc. by macro family.
  - Visible comment markers such as `// addressBlock:` and `// base address:` suggest this file is generated from an ASIC register database.

- **Important symbol families visible in this chunk**
  - `mmOTG{0..4}_*`: timing generator / output timing controller registers. Includes horizontal/vertical totals, blanking, sync, interlace, stereo, snapshot, interrupt, update lock, double-buffer, CRC windows/data, DRR, global sync, master update, DSC start position, and pipe update status.
  - `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_*`, `mmODM_*`: misc OPTC-wide control and ODM/power/clock registers.
  - `mmDC_PERFMON17_*`, `mmDC_PERFMON18_*`: display performance monitor counters and control/state registers.
  - `mmDC_I2C_*`: display I2C/DDC engine control, arbitration, per-DDC speed/setup, transactions, EDID detect, and read-request interrupt.
  - `mmDIO_*`: scratch, memory power, clock, power-management, soft reset, generic interrupt, HDMI RX status timer.
  - `mmHPD{0..4}_*`: hot-plug-detect interrupt/control/filter registers.
  - `mmDP_AUX{0..4}_*`: DisplayPort AUX channel control, arbitration, software/low-speed data paths, PHY TX/RX controls/status, GTC sync, wake control.
  - `mmVPG{0..2}_*`: video packet generator registers for generic packets, GSP updates, ISRC, MPEG info.
  - `mmAFMT{0..2}_*`: audio formatter registers for audio/VBI/infoframe packet control, IEC 60958 words, ramp, CRC, status, source control, power.
  - `mmDME{0..2}_*`: DME control/memory control.
  - `mmDIG{0..2}_*`: digital frontend/backend, HDMI packet/infoframe/ACR/TMDS, test pattern, CRC, lane enable, force disable.
  - `mmDP{0..2}_*`: DP link/video/DPHY/training/CRC/secondary packet/MSE/MSO/DSC/ALPM/GSP control. The chunk ends partway through `DP2`.

- **Dependencies and integration role**
  - Consumed by lower-level AMDGPU/DC display code that performs MMIO register reads/writes.
  - Likely paired with separate mask/shift headers for bitfields; this file only supplies addresses.
  - The repeated naming conventions are important for shared helper code that switches between instances by macro set or offset tables.
  - Register groups align with the hardware pipeline: timing generation (`OTG`) -> output formatting (`VPG`, `AFMT`, `DIG`) -> link transport (`DP`, `AUX`, `HPD`, `I2C`).

- **Configuration/data patterns worth noting**
  - Every register has a companion `*_BASE_IDX`, uniformly `2` in this chunk; callers may use that in address calculation or register accessor metadata.
  - Per-instance address blocks advance in regular strides:
    - `OTG0` through `OTG4`
    - `HPD0` through `HPD4`
    - `DP_AUX0` through `DP_AUX4`
    - `DIG0` through `DIG2`
    - `DP0` through `DP2`
  - Comments expose logical hardware blocks and block base addresses, which helps map software subsystems to IP blocks.

- **Risks**
  - Because this is data-only, the main risk is misuse: wrong instance family, wrong offset table version, or mixing these offsets with masks/shifts from another DCN generation.
  - The strong repetition makes copy/paste or generation mismatches hard to spot manually.
  - As a partial chunk, it is unsafe to assume completeness of any block family or the full register inventory for the file.
  - ABI/tooling relevance is high: any consumer generating tables, tracing register accesses, or validating MMIO programming must match these exact symbolic offsets.

- **Study notes**
  - Treat this header as an address dictionary, not as behavior documentation.
  - Start from one pipeline family and compare repeated instances; `OTG0` vs `OTG1` clearly shows the replicated register layout.
  - For functional understanding, the most informative visible clusters are:
    - `OTG_*` for scanout timing and update synchronization
    - `DP_*`/`DP_AUX_*` for DisplayPort transport and sideband link management
    - `DIG_*`/`AFMT_*`/`VPG_*` for HDMI/DP packet/audio formatting
    - `HPD_*`/`DC_I2C_*` for connector detection and DDC/EDID access
  - Since the chunk ends inside `mmDP2_*`, any notes about later DP2 registers or higher-numbered DIG/DP blocks would be speculative and should be avoided.
