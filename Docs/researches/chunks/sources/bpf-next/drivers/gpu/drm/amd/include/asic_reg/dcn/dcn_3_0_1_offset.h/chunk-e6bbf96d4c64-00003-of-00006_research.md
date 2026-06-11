## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

This chunk is a hardware register-offset table for AMD DCN 3.0.1 display blocks. It contains `#define` macros mapping symbolic register names to MMIO offsets, plus matching `..._BASE_IDX` macros, and is clearly data-only infrastructure rather than executable logic. The visible portion spans late DPP2 color-management registers, then large DPP3, OPP/OPTC, DIO, AUX, and DIG0 register ranges.

Purpose and important symbols:
- Naming follows `mm<block><instance>_<register>`; e.g. `mmCM3_CM_GAMCOR_LUT_DATA`, `mmOTG0_OTG_H_TOTAL`, `mmDP_AUX1_AUX_CONTROL`.
- Each register also has a `..._BASE_IDX` companion, always `2` in this slice, which callers likely combine with block base tables or register-address helpers.
- `addressBlock` and `base address` comments segment the file into hardware IP blocks, which is the main structural guide for reading it.
- Major visible families:
  - `CM2_*`: end of DPP2 color pipeline, including shaper RAM A/B, `CM_3DLUT_*`, memory power, test/debug.
  - `DPP_TOP3_*`, `CNVC_CFG3_*`, `CNVC_CUR3_*`, `DSCL3_*`, `CM3_*`: DPP3 top control, format conversion, cursor, scaler, and full color-management path. `CM3_*` is especially dense: post CSC, gamut remap, gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper, and 3D LUT programming.
  - `DC_PERFMON12/13/14/15/16_*`: per-block performance monitor registers.
  - `FMT0..3_*`, `DPG0..3_*`, `OPPBUF0..3_*`, `OPP_PIPE*`, `OPP_PIPE_CRC*`: output pixel processor formatting, test-pattern generation, buffers, pipe control, and CRC capture for four instances.
  - `ODM0..3_*`, `OTG0..3_*`, `OPTC_*`: output timing generator and output data merger programming, including timing totals, syncs, CRC windows, stereo, DRR, GSL, double-buffer/update locks, and memory power controls.
  - `DC_I2C_*`, `HPD0..3_*`, `DP_AUX0..3_*`, `DIO_*`: display I/O sideband/control registers for DDC/I2C, hotplug detect, DisplayPort AUX, scratch/power/clock management.
  - `VPG0_*`, `AFMT0_*`, `DME0_*`, `DIG0_*`: video packet generator, audio formatter, metadata engine, and digital output/HDMI packetization controls.

Dependencies and integration role:
- This header depends on companion register-field headers elsewhere in the AMD display stack: offsets alone are not enough without masks/shifts and MMIO access helpers.
- Driver code in DCN pipe/resource/color/output programming paths will include this file to translate high-level display configuration into exact ASIC register writes.
- It is ABI-adjacent to hardware/firmware: these constants must match the silicon register map exactly, so even small mistakes become hard hardware-facing bugs.

Risks:
- Very high copy/paste risk across instances (`0..3`, `A/B`, `R/G/B`) because names differ only slightly.
- Mixing related tables is easy: `CM*_GAMCOR_*`, `CM*_BLNDGAM_*`, `CM*_SHAPER_*`, and `CM*_3DLUT_*` are separate stages with similar register patterns.
- `BASE_IDX` being uniform in this chunk may tempt incorrect assumptions elsewhere; code should not hardcode that pattern unless the whole family guarantees it.
- This is only a partial view: the chunk starts mid-definition and ends mid-`DIG0_HDMI_GENERIC_PACKET_*`, so completeness of any block should not be assumed from this excerpt.

Study notes:
- Read by block comment boundaries, not linearly; each `addressBlock` is effectively a miniature register bank.
- The DPP3 `CM3_*` region is the most semantically rich part of this chunk and outlines the display color pipeline order: CSC/remap -> gamma/blend gamma -> shaper -> 3D LUT.
- The repeated instance layouts (`FMTn`, `DPGn`, `OTGn`, `AUXn`, `HPDn`) suggest code generation or templated hardware descriptions; manual maintenance here would be fragile.
- For reverse mapping driver behavior, first identify the hardware block prefix in C code, then use this header only to locate the register number.
