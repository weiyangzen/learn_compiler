## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

This chunk is a generated-style AMD DCN 3.5.1 register offset header. It defines preprocessor constants mapping display-controller hardware register names to MMIO/register offsets, plus paired `_BASE_IDX` constants. The visible content is entirely macro data, not executable logic.

Purpose: provide symbolic register offsets for AMDGPU display code, especially DC/DIO/DCIO blocks used by DisplayPort, HDMI/TMDS, AUX, VPG, AFMT audio formatting, DME, GPIO/DDC/HPD, UNIPHY, and panel power sequencing.

Important symbols and structure:
- `regDP_AUX4_*`: tail of AUX4 DisplayPort AUX PHY/control/status register definitions.
- Repeated DIG pipelines:
  - `regVPG0_*` through `regVPG4_*`: video packet generator registers, including generic packet access/data, GSP update controls, MPEG/ISRC info, and memory power.
  - `regAFMT0_*` through `regAFMT4_*`: audio formatter registers for ACP, VBI/audio packet control, HDMI audio info, IEC 60958 fields, CRC, ramp controls, status, interrupts, and memory power.
  - `regDME0_*` through `regDME4_*`: DME control and memory control.
  - `regDIG0_*` through `regDIG4_*`: digital frontend/backend, HDMI packet/audio/infoframe/ACR/TMDS controls, CRC/test pattern/FIFO/version registers.
  - `regDP0_*` through `regDP4_*`: DisplayPort link, MSA, DPHY, secondary-data/audio, MST/MSE, DSC, ALPM, GSP, symbol counters, and metadata transmission registers.
- DCIO/global display I/O:
  - `regDC_GENERICA`, `regDC_GENERICB`, `regDCIO_CLOCK_CNTL`, `regDC_REF_CLK_CNTL`, UNIPHY link/channel crossbar controls, soft reset, pattern generator, pinstraps, swaplock/genlock pad controls.
- GPIO/DDC/HPD:
  - `regDC_GPIO_DDC1_*` through `DDC5_*`, `DDCVGA_*`, `HPD_*`, `GENLK_*`, drive strength, AUX control, pullup/RX enable, and power-sequencing GPIO registers.
- UNIPHY reserved blocks:
  - `regDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0..57`
  - `regDCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0..57`
  - `regDCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0..57`
  - `regDCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED0..57`
- Panel power sequencing begins at the end:
  - `regPWRSEQ0_DC_GPIO_PWRSEQ_EN`
  - `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL`
  - `regPWRSEQ0_DC_GPIO_PWRSEQ_MASK`
  - `regPWRSEQ0_DC_GPIO_PWRSEQ_A_Y`
  - `regPWRSEQ0_PANEL_PWRSEQ_CNTL`
  - chunk cuts off at `regPWRSEQ0_PANEL_PWRSEQ_STATE`.

Configuration pattern:
- Every visible register macro has a matching `_BASE_IDX` macro, and all visible `_BASE_IDX` values are `2`.
- Address blocks are annotated in comments with hardware block names and base addresses, for example `dce_dc_dio_dig0_*`, `dce_dc_dcio_dcio_chip_dispdec`, and `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`.
- DIG/DP instances are regular and offset-shifted: visible instances `0..4` repeat the same register families with different numeric offsets and address block base comments.

Dependencies:
- This header depends on consumers knowing the AMDGPU register access convention: these `reg*` offsets and base-index values are normally consumed by register tables/macros elsewhere in the AMD display driver.
- It does not include type definitions, bit masks, shifts, or accessor functions in this chunk; those must come from other headers/source files not shown.

Integration role:
- Acts as ABI/binary-tooling-relevant hardware metadata: wrong values would make the driver read/write incorrect MMIO registers.
- Likely included by DCN 3.5.1 display resource or hardware-sequencing code to populate register address tables for per-link/per-DIG/per-DP operations.
- The repeated DIG/DP/VPG/AFMT/DME families support multi-output display pipelines.

Risks:
- Manual edits are high risk because offsets are dense, repetitive, and hardware-specific.
- Copy/paste mistakes between DIG/DP instances could silently target the wrong display engine.
- The `_BASE_IDX` value is uniform here; changing one inconsistently could break register access calculation.
- Some address blocks have gaps and reserved ranges; code must not assume contiguous semantic registers from contiguous macro values.
- The chunk is partial at both boundaries, so complete coverage of AUX4 and PWRSEQ0 cannot be assessed from this view.

Study notes:
- Treat this file as generated register-map data, not hand-authored logic.
- When studying consumers, search for exact macro names like `regDP0_DP_LINK_CNTL`, `regDIG0_HDMI_CONTROL`, or `regDC_GPIO_HPD_A`.
- Compare instance families by suffix rather than numeric value: `regDPn_DP_*`, `regDIGn_*`, `regAFMTn_*`, and `regVPGn_*` are the useful conceptual groupings.
- For bit meanings, this offset header is insufficient; pair it with the corresponding mask/shift headers for DCN 3.5.1.
