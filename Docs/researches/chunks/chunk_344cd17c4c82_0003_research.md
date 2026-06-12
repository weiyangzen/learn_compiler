# Chunk Research: chunk_344cd17c4c82_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Line range: 7723-11771

## Scope

This chunk is a generated register field mask/shift table for AMD DCE 11.0 display hardware. It contains only C preprocessor `#define` constants, with the naming pattern:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

There are no callable functions, structs, enums, or executable control-flow constructs in this range. The effective API is the macro surface consumed by register read/modify/write helpers elsewhere in the AMDGPU DRM driver.

## Register Areas Covered

The chunk starts in the middle of DMCU perfmon interrupt routing and ends inside UNIPHY power-control fields:

- Lines 7723-8246: DMCU performance monitor and DPRX interrupt routing fields. These include `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3` through `MASK5`, `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`, and `DMCU_DPRX_INTERRUPT_STATUS1`/enable/XIRQ select fields. The fields cover DCFE3-5, WB, DCRX, DCFEV, DCI/DCO/DCCG perf counters, DisplayPort receiver stream events, DPHY error thresholds, AUX/I2C/CPU interrupts, and timeout interrupts.
- Lines 8247-8568: DisplayPort link, video, DPHY, MSA, secondary-data, MST/MSE, and DP debug fields. Notable registers include `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, `DP_DPHY_*`, `DP_SEC_*`, and `DP_MSE_*`.
- Lines 8569-8922: AUX channel control/status/debug fields. This covers AUX arbitration, software and link-service status, DPHY RX/TX tuning/status, GTC sync control/status/data, and DP AUX debug readbacks.
- Lines 8923-8990: DVO output fields, including enable/source selection, output mode, clock/data control, CRC, FIFO error status, and debug selectors.
- Lines 8991-9156: Frame buffer compression fields under `FBC_*`, including enable/control, idle masks, compression mode, debug, indirect LUT slots, CSM offsets, client region mask, CSR debug data, misc controls, and status.
- Lines 9157-9300: Formatter fields under `FMT_*`, including component clamps, dynamic expansion, bit depth and dithering, temporal dither seeds/patterns, CRC signatures, and debug controls.
- Lines 9301-9484: Line buffer and multi-view pipeline support under `LB_*`, `MVP_*`, and `DC_MVP_LB_CONTROL`. These fields describe data format, memory control/status, vline/vblank interrupt/status bits, keyer colors, buffer urgency/status, AFR flip FIFO/line controls, MVP CRC/debug/status, and LB update coupling.
- Lines 9485-9644: Video line-buffer variant fields under `LBV_*`, including luma/chroma counters and otherwise similar memory, vline/vblank, keyer, buffer, and debug fields.
- Lines 9645-9868: MVP control/debug fields, including super-AA/AFR controls, FIFO status, slave/inband status, black keyer, CRC, receive counters, and many numbered debug registers.
- Lines 9869-10170: Scalar fields under `SCL_*`, `VIEWPORT_*`, `EXT_OVERSCAN_*`, and `SCLV_*`. These define coefficient RAM access, mode/tap/control fields, filter ratios and initial phases, update controls, viewport dimensions, overscan, mode-change detection, and video/chroma scalar variants.
- Lines 10171-10568: Color-management fields. This includes update locking, input/output CSC matrix coefficients, prescale, denorm clamp ranges, gamma correction LUT and region controls, FIFO error flags, input gamma LUT controls, black/white offsets, and color-management debug selectors.
- Lines 10569-10802: Underlay graphics plane fields under `UNP_*`, covering plane enable/control, luma/chroma surface addresses, pitch, offsets, extents, update control, outstanding request limits, in-use addresses, DVMM PTE controls, interrupt status/control, stereo flip, CRC, rotation, line-buffer gaps, and debug.
- Lines 10803-11364: Legacy VGA register field masks and shifts. This includes VGA generic, DAC, sequencer, CRT controller, graphics controller, attribute controller, render/source/reset/mode/surface/memory/HDP/cache/status/interrupt/main/test/debug controls, and per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`.
- Lines 11365-11771: DAC PHY, display PLL/PPLL, and UNIPHY fields. This covers `BPHYC_*`, `PLL_*`, `VGA25/28/41_PPLL_*`, `DISPPLL_BG_CNTL`, `PPLL_*`, `UNIPHY_TX_CONTROL1` through `UNIPHY_TX_CONTROL4`, and the first part of `UNIPHY_POWER_CONTROL`.

## APIs And Consumers

The exported API is compile-time constants for MMIO bitfield manipulation. Typical consumers combine a register value with a `_MASK` to isolate or clear a field, and use the matching `__SHIFT` to encode or decode field values. The header does not provide helpers itself, so correctness depends on external driver macros and functions that pair these constants with register offsets from sibling generated headers.

Field pairs are mostly one-to-one. A consumer should treat each `_MASK` and `__SHIFT` as an inseparable pair scoped to its register. Reusing a field value across similarly named blocks can be unsafe unless the mask and shift match exactly, because the chunk mixes one-bit enables/status flags, multi-bit selectors, full-width data registers, and overlapping status/clear aliases.

## Control Flow

There is no local runtime control flow. Hardware-facing control flow is implied by the register semantics:

- Interrupt routing and status fields are intended for sequences that read occurrence bits, write clear bits, enable delivery to the DMCU microcontroller, and choose XIRQ routing.
- DP link and stream fields participate in link training, stream enable/disable deferral, M/N timing, DPHY training patterns, CRC collection, secondary packet programming, and MST/MSE bandwidth programming.
- AUX fields support request arbitration, command execution, status polling, interrupt acknowledgement, GTC synchronization, and debug readback.
- FBC, FMT, LB/LBV, MVP, SCL/SCLV, color, and UNP fields are normally programmed as part of atomic display pipeline updates, often behind update-lock or double-buffer mechanisms defined here.
- VGA and PLL/UNIPHY fields are low-level mode-setting state, where sequencing with reset, power, lock, calibration, and update-pending bits is handled by external code.

## State

This chunk defines hardware-visible state rather than software state. Important state categories include:

- Interrupt state: occurred, clear, enable, mask, ack, and XIRQ select fields for DMCU, DPRX, DP, AUX, line buffer, VGA, and underlay graphics events.
- Link/stream state: DP training complete/status, pixel format, lane count, VBID/MSA values, DPHY scrambler/training/CRC controls, secondary packet timing, and MSE allocation tables.
- Buffer/compression state: FBC mode/LUT/misc/status, line buffer memory and urgency state, FIFO error/status fields, and underlay outstanding request limits.
- Pipeline geometry and filtering state: scalar ratios, taps, coefficient RAM indexes/data, viewport starts/sizes, overscan, vline/vblank counters, and chroma-specific SCLV/LBV state.
- Color state: CSC matrix values, prescale values, denorm clamp ranges, gamma correction regions, LUT read/write indices, and input gamma/black-white offsets.
- Legacy and clocking state: VGA indexed register state, per-display VGA routing enables, PLL divisors, spread spectrum, lock/update/debug state, VGA PPLL controls, and UNIPHY transmitter/power controls.

## Dependencies

This header depends on the generated register-offset header for matching register names and on AMDGPU/DCE register access helpers for actual reads and writes. It also depends on the hardware specification preserving the encoded bit positions; there is no runtime validation in this file.

Cross-file consumers are expected in display manager, DCE, DC, BIOS/parser, IRQ, link, AUX/DDC, FBC, color, cursor/plane, and clock programming code under the AMDGPU DRM tree. The macro names suggest coupling to DisplayPort (`DP_*`, `AUX_*`), DMCU firmware interrupt handling (`DMCU_*`), display pipeline programming (`FMT_*`, `LB*`, `SCL*`, `COL_MAN_*`, `UNP_*`), legacy VGA (`VGA_*`, `CRT*`, `GRA*`, `ATTR*`), and PHY/PLL code (`PLL_*`, `PPLL_*`, `UNIPHY_*`).

## Risks

- Because this is generated hardware metadata, a wrong mask or shift silently corrupts MMIO programming. There are no local type checks or range checks.
- Several registers expose status and write-one-to-clear aliases on the same bit positions, especially `DMCU_DPRX_INTERRUPT_STATUS1`. Consumers must distinguish read status from write clear behavior even though the mask values are identical.
- The chunk begins mid-register group at `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3`; fields for earlier DCFE instances are in the previous chunk. A merged analysis must not infer that DCFE0-4 enable definitions are absent from the file.
- The chunk ends before completing the `UNIPHY_POWER_CONTROL` family; later UNIPHY PLL, spread-spectrum, or power bits continue in the next chunk.
- Many similarly named blocks differ only by suffix (`LB`/`LBV`, `SCL`/`SCLV`, luma/chroma `_L`/`_C`, `VGA25/28/41`). Mechanical substitutions can target the wrong pipe, plane, channel, or PLL.
- Full-width masks such as data/debug/LUT registers (`0xffffffff`) require callers to avoid shifting beyond width and to preserve write semantics expected by indexed register access.

## Unresolved Cross-Chunk References

- Lines before 7723 contain the earlier part of `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3` and prior perfmon enable masks, including related DCFE0-4 fields.
- Lines after 11771 continue `UNIPHY_POWER_CONTROL` and likely the rest of the UNIPHY/PHY register field set.
- Register address definitions are not in this chunk; the corresponding `dce_11_0_d.h` or related generated headers are needed to map these field macros to MMIO offsets.
- The actual semantic interpretation of enumerated field values, legal ranges, reset values, and programming order is not encoded here and must come from hardware documentation or consumer code.
