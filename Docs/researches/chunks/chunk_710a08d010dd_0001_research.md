# Chunk Research: chunk_710a08d010dd_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 1-2498

## Scope

This chunk is the opening portion of a generated-style AMD DCE 12.0 register offset header. It contains the license, the opening include guard `_dce_12_0_OFFSET_HEADER`, and a large sequence of preprocessor constants mapping display-controller register symbolic names to MMIO/register offsets plus per-register `_BASE_IDX` selectors. There are no C functions, structs, enums, inline routines, or executable statements in this range.

The chunk defines 1,211 visible register-offset macros in this range, paired with 1,209 `_BASE_IDX` macros, plus the include guard macro. The apparent register/base imbalance is because line 2498 ends on `mmDCRX_PHY_MACRO_CNTL_RESERVED16` while its `_BASE_IDX` partner starts in the next chunk.

## API Surface

The public API exported by this chunk is entirely macro based:

- Include guard: `_dce_12_0_OFFSET_HEADER` starts at lines 21-22 and is not closed in this chunk.
- Register offset macros: names generally use the `mm...` prefix and expand to hexadecimal register offsets, for example `mmDC_PERFMON0_PERFCOUNTER_CNTL`, `mmMCIF_WB0_MCIF_WB_BUFMGR_SW_CONTROL`, `mmVGA_RENDER_CONTROL`, `mmDCHUB_FB_LOCATION`, `mmAZALIA_CONTROLLER_CLOCK_GATING`, `mmDC_GPIO_DDC1_MASK`, and `mmDPRX_DPHY_READY`.
- Base-index macros: every complete register macro normally has a matching `<register>_BASE_IDX` macro. Values visible here are mostly `2`, with special VGA legacy apertures using `0` or `1`.
- Address-block comments: `// addressBlock:` and `// base address:` comments group generated definitions by hardware block, but they do not affect compilation.

The named address blocks that start in this chunk are:

- `dce_dc_dispdec_VGA_MEM_WRITE_PAGE_ADDR` at lines 26-29.
- `dce_dc_dispdec_VGA_MEM_READ_PAGE_ADDR` at lines 32-35.
- `dce_dc_dc_perfmon0_dispdec` at lines 38-57.
- `dce_dc_dc_perfmon13_dispdec` at lines 60-79.
- `dce_dc_dc_displaypllregs_dispdec` at lines 82-121.
- `dce_dc_dccg_pll0_dispdec` at lines 124-209.
- `dce_dc_dc_perfmon1_dispdec` at lines 212-231.
- `dce_dc_mcif_wb0_dispdec` at lines 234-315.
- `dce_dc_mcif_wb1_dispdec` at lines 318-399.
- `dce_dc_mcif_wb2_dispdec` at lines 402-483.
- `dce_dc_cwb0_dispdec` at lines 486-503.
- `dce_dc_cwb1_dispdec` at lines 506-523.
- `dce_dc_dc_perfmon9_dispdec` at lines 526-545.
- `dce_dc_dispdec` starts at line 548 and continues past line 2498.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control structure is the include guard:

- `#ifndef _dce_12_0_OFFSET_HEADER`
- `#define _dce_12_0_OFFSET_HEADER`

The closing `#endif` is outside this chunk. Inclusion behavior therefore depends on later chunks preserving the guard closure. All other lines are unconditional macro definitions once the guard is active.

## State Modeled

Although this chunk has no mutable software state, its macros model hardware state addressability for DCE 12.0 display registers. Major state groups visible in the range include:

- VGA and legacy indexed register access: page-address registers, VGA memory/render controls, sequencer/reset controls, CRTC/attribute/graphics indexed aliases, DAC index/data aliases, and VGA source controls.
- Performance monitor blocks: `DC_PERFMON0`, `DC_PERFMON1`, `DC_PERFMON9`, and `DC_PERFMON13` counters, controls, state, current values, high/low counter values, and interrupt/misc registers.
- PLL and display clock state: PPLL voltage/mode/frequency/bandwidth/calibration/observe controls, DCCG DTOs, pixel-rate controls for CRTC instances, audio DTOs, display/ref/symbol clocks, gate-disable controls, and time-base divisors.
- MCIF writeback state: three replicated `MCIF_WB0` through `MCIF_WB2` buffer-manager groups covering software control, current line, buffer status, pitch, Y/C addresses and offsets for four buffers, arbitration, SCLK change, watermark, QoS, luma/chroma size, warm-up, clock-gating, and self-refresh controls.
- CWB capture/writeback state: `CWB0` and `CWB1` controls, fence parameters, CRC masks, and CRC results.
- Frame-buffer compression and power gating: FBC control/status, compressed surface address/pitch, indirect LUTs, CSM region offsets, pipe power-gating config/enable/status for pipes 0-5, DSI and DCFEV power-gating, DCPG interrupts, and DC IP request/status registers.
- DMIF/DCI/DCHUB memory path state: DMIF arbitration/status, per-pipe arbitration and max-request controls, low-power tiling, MCIF combine/outstanding counters, RBBMIF timeout/status, DCI memory power and clock controls, DVMM fault/PTE controls, cursor memory controls, and DCHUB framebuffer/AGP/DRAM aperture registers.
- Writeback scaler and color conversion state: WB enable/config/reset/warm-up, CNV mode/window/source/CSC/test CRC controls, WBSCL coefficient RAM, tap/filter ratios and init values, clamp/overflow/backpressure, and RAM shutdown.
- DMCU/backlight/ABM state: DMCU control/status/interrupt/scratch/firmware/checksum/communication registers, BL1 PWM and ABM registers, DC_ABM1 ACE coefficients and thresholds, histogram/luma statistics, sample rates, histogram result registers, and DMCU perfmon interrupt routing.
- Audio and codec state: Azalia controller clocking, DTOs, DMA controls, stream arbitration, payload capability, CRC controls/results, memory power, codec root/function parameters, and audio port connectivity.
- DAC/I2C/DCO/display interrupt state: DAC enable/source/CRC/autodetect/power/comparator registers, DC I2C and generic I2C controls/status/data/pin selection, DCO scratch/power/clock/reset/interrupt fields, format memory controls, and display interrupt continuation registers.
- DCIO, GPIO, link, panel, and timer state: generic DC registers, UNIPHY link and crossbar controls, pin straps, LVTMA panel power sequence, backlight PWM, genlock/swaplock, GPU timer read/start positions, DCIO reset/clock/impedance calibration, semaphores, GPIO mask/A/EN/Y groups for DDC, DDCVGA, sync, HPD, power sequence, I2C pads, and AUX controls.
- DPHY/DPRX/DCRX receiver state: DPHY reserved macro controls, DPRX AUX reference/control/status/KSV/message buffer and pending registers, DPRX DPHY DPCD lane/training/link-quality/error/status/deskew controls, DCRX clock/reset/gating controls, and the start of DCRX PHY reserved macro controls.

## Dependencies

This header depends only on the C preprocessor. It does not include any other file in this chunk and introduces no type or function dependencies.

Practical consumers elsewhere in the AMD DRM tree are expected to combine these offset macros with:

- register access helpers that accept `mm...` offset symbols and `_BASE_IDX` selectors;
- related DCE 12.0 bitfield/mask headers that define field-level masks and shifts for the same registers;
- ASIC-specific tables or generated register lists that assume these exact names and offsets.

The `_BASE_IDX` constants are part of the dependency contract: using an offset with the wrong base index can address the wrong MMIO aperture even when the symbolic register name is correct.

## Risks

- Generated-register fragility: hand editing, reformatting, or regenerating only part of this file can silently break driver register access.
- Duplicate numeric offsets are intentional in several legacy VGA/indexed regions, such as multiple VGA/DAC/attribute aliases sharing offsets around lines 592-630. Consumers must use the right semantic alias, not infer uniqueness from the numeric offset.
- Base-index mixing is a high-risk failure mode. Early `mmdispdec_*` page-address macros use base index `0`, many legacy VGA/DCCG entries use base index `1`, and most later display/core registers use base index `2`.
- Reserved macro blocks such as `mmPLL_MACRO_CNTL_RESERVED*`, `mmDPHY_MACRO_CNTL_RESERVED*`, `mmDAC_MACRO_CNTL_RESERVED*`, and `mmDCRX_PHY_MACRO_CNTL_RESERVED*` expose hardware address slots with little semantic information. Incorrect use requires external register documentation or matching mask headers.
- The chunk boundary splits a macro pair: `mmDCRX_PHY_MACRO_CNTL_RESERVED16` is defined at line 2498, while `mmDCRX_PHY_MACRO_CNTL_RESERVED16_BASE_IDX` is outside this chunk.
- The file-level include guard is opened here but not closed here; syntax validity depends on later chunks.

## Unresolved Cross-Chunk References

- The `dce_dc_dispdec` address block starts at line 548 and continues past line 2498. Later chunks must complete the DCRX PHY reserved macro run and all remaining DCE 12.0 register definitions.
- The matching `_BASE_IDX` for `mmDCRX_PHY_MACRO_CNTL_RESERVED16` is expected immediately after this range in the next chunk.
- The closing `#endif` for `_dce_12_0_OFFSET_HEADER` is outside this chunk.
- Bit-level meanings, field masks, shifts, reset values, and legal programming sequences are not present in this offset header chunk and must be resolved from companion register mask/shift headers or AMD hardware documentation.
- Actual register read/write control flow is not visible here; consumers in driver implementation files determine ordering, locking, polling, and error handling.
