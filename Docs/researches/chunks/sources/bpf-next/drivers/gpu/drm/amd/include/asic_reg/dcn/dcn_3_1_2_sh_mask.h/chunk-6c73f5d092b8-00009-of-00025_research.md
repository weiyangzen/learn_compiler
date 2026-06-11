## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h` (chunk)

- **Purpose:** This chunk is a register bitfield mask header for DCN 3.1.2 display hardware. It defines `__SHIFT` and `_MASK` macros used to pack/unpack MMIO register fields for DPP/color-management/scaler/perfmon blocks, not executable logic.

- **Important symbols/configuration:**
  - `CM2_*` and `CM3_*` cover color-management state for DPP instances 2 and 3: gamma/blend-gamma/shaper/HDR 3D LUT programming, RAMA/RAMB piecewise-linear region layout, LUT indices/data, output normalization/offsets, and memory power control.
  - `DPP_TOP2_*` / `DPP_TOP3_*` expose top-level DPP enable, clock gating, soft reset, CRC capture, and host-read throttling.
  - `DC_PERFMON13_*` / `DC_PERFMON14_*` define performance counter selection, run/stop behavior, interrupt/ack bits, and counter state reporting.
  - `CNVC_CFG3_*` configures pixel format conversion for DPP3: surface format, expansion/bypass, channel crossbar, color keying, alpha LUT, pre-dealpha/realpha, pre-CSC matrices, coefficient format, and pre-degamma.
  - `CNVC_CUR3_*` controls DPP3 cursor enable/mode/colors/fp scale-bias.
  - `DSCL3_*` covers scaler tap RAM programming, scale ratios/init values, taps, overscan, recout/mpc sizing, line-buffer partitioning, and memory power/obuf control.

- **Dependencies:** These macros depend on companion register address headers and common bitfield helpers used by AMD DRM code to read/write hardware registers. The visible file itself only supplies field constants; actual register access and sequencing live elsewhere.

- **Integration role:** Driver code for DCN pipes can use these definitions to:
  - program LUT-backed transfer functions (`GAMCOR`, `BLNDGAM`, `SHAPER`, `3DLUT`);
  - control DPP pipe clocks/reset/power domains;
  - configure scaler geometry and filter coefficients;
  - set format-conversion and cursor behavior;
  - gather CRC/perfmon diagnostics.

- **Risks:**
  - This file is highly repetitive and instance-specific (`2` vs `3`), so wrong-block copy/paste bugs are easy.
  - Region programming fields (`*_REGION_*`, `*_START_*`, `*_END_*`) are numerically dense and hardware-specific; mixing LUT offset vs segment count vs base/slope fields would silently corrupt transfer functions.
  - Power-control/status bits (`*_MEM_PWR_*`) imply ordering requirements that are not expressed here.
  - Partial chunk ends mid-`DC_PERFMON14_PERFMON_CNTL`; any conclusions about that block should stay limited.

- **Study notes:**
  - Treat the naming pattern as the main map: `BLOCK__FIELD__SHIFT` and `BLOCK__FIELD_MASK`.
  - `RAMA`/`RAMB` appear to be dual LUT banks for several CM units; studying bank-switch or host-select code elsewhere will clarify update flow.
  - `*_MODE_CURRENT`, `*_UPDATE_PENDING`, and `*_HOST_SEL` bits are likely important for safe double-buffered programming.
  - The address-block comments partition the hardware cleanly; they are the best anchor for matching later driver code to specific submodules.
