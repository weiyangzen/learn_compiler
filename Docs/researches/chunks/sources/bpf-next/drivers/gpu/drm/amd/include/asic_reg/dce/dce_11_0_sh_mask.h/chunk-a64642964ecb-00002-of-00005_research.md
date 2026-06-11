## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h` (chunk)

**Purpose**  
This chunk is a pure bitfield-definition header for AMD DCE 11.0 display hardware registers. It exposes `*_MASK` and `*_SHIFT` macros so driver code can pack/unpack register fields without hardcoding bit positions. There is no executable logic here; the value is in the naming contract.

**Important visible symbol families**  
- `DC_GPIO_*`, `PHY_AUX_CNTL`, `DC_GPIO_I2CPAD_*`: GPIO, AUX/DDC/I2C pad control, pad strengths, sync/vsync/hsync inputs, power-sequencing signals.
- `DVO_*`, `DAC_MACRO_CNTL_RESERVED*`, `UNIPHY_MACRO_CNTL_RESERVED*`, `DCRX_PHY_MACRO_CNTL_RESERVED*`, `DPHY_MACRO_CNTL_RESERVED*`: analog / link-phy related control and large blocks of reserved full-register fields.
- `GRPH_*`: primary graphics plane programming:
  - format/tiling/layout in `GRPH_CONTROL`
  - primary/secondary/compression surface addresses and high-address registers
  - pitch, crop/start/end, flip/update control, interrupt status, DFQ/XDMA/underflow handling
  - stereo sync, rotation, surface counters
- Color pipeline blocks:
  - `INPUT_GAMMA_CONTROL`
  - `PRESCALE_*`
  - `INPUT_CSC_*`, `OUTPUT_CSC_*`, `COMM_MATRIXA/B_*`
  - `DENORM_CONTROL`, `OUT_ROUND_CONTROL`, `OUT_CLAMP_*`
  - `DEGAMMA_CONTROL`, `GAMUT_REMAP_*`, `REGAMMA_*`
  - `DC_LUT_*`
- `CUR_*`: hardware cursor enable, mode, address, hotspot, stereo, update/locking.
- `DVMM_*`: page-table / PTE behavior for display memory access.
- `DIG_*`, `TMDS_*`, `HDMI_*`, `AFMT_*`: digital frontend/backend, TMDS/HDMI packetization, CRC/test patterns, audio infoframes, IEC60958 channel status, ACR, generic packets.
- `DMCU_*`, `MASTER_COMM_*`, `SLAVE_COMM_*`, `DMCU_PERFMON_*`: display microcontroller control, RAM access, firmware windowing/checksum, interrupt routing, host/uC comms, and performance monitor interrupt status.

**Dependencies / integration role**  
- Intended to be consumed by companion register-address headers and register access helpers/macros in the AMD display stack.
- The naming scheme strongly implies a standard usage pattern like:
  - clear field bits with `~FOO__BAR_MASK`
  - insert value with `(value << FOO__BAR__SHIFT) & FOO__BAR_MASK`
  - extract value with `(reg & FOO__BAR_MASK) >> FOO__BAR__SHIFT`
- This file is ABI-adjacent: any mismatch between these masks/shifts and actual silicon programming would directly corrupt register writes.

**Risks visible in this chunk**  
- Chunk boundary truncation: the first visible token is incomplete (`Y__DC_GPIO_ENA_BL_Y__SHIFT 0x10`), so this is not a self-contained file view.
- ASIC-family specificity: these macros are clearly for `dce_11_0`; reusing them with a different DCE/DCN generation would be dangerous.
- Reserved-register fields (`*_RESERVED*`) occupy large parts of the chunk; writing them casually would be risky because semantics are intentionally unspecified here.
- Several interrupt/status blocks define both “occurred” and “clear/ack” bits at the same positions. Consumer code must understand write-one-to-clear vs read-only semantics from the real register spec; this header alone does not encode that behavior.
- Address registers are split into low/high parts for surfaces and cursor buffers, so callers must combine them correctly for full addresses.
- Many graphics fields encode tiling/pipe/bank/array modes; invalid combinations are not prevented by this header.

**Study notes**  
- Treat this file as a dictionary, not logic. The useful unit is the register family, not individual macros.
- The most operationally important clusters in this chunk are `GRPH_*`, `CUR_*`, `DC_LUT_*`/`REGAMMA_*`, `DIG_*`/`HDMI_*`/`AFMT_*`, and `DMCU_*`.
- For later code reading, map consumer code by these families:
  - plane programming and flips -> `GRPH_*`
  - cursor updates -> `CUR_*`
  - color management -> `CSC`, `LUT`, `DEGAMMA`, `REGAMMA`, `GAMUT_REMAP`
  - HDMI/audio packet generation -> `HDMI_*`, `AFMT_*`
  - microcontroller power/firmware/interrupt plumbing -> `DMCU_*`
- The file appears highly repetitive and likely generated from hardware register descriptions, so correctness depends more on source generation/spec alignment than on hand-maintained logic in this header.
