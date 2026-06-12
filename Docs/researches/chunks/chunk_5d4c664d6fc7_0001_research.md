# Chunk Research: chunk_5d4c664d6fc7_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`  
Line range: 1-4132

## Scope

This chunk covers the beginning of the generated AMD DCE 11.0 register shift/mask header. It starts with the license and include guard, then defines C preprocessor constants for register bit fields from display-controller power gating through GPIO power-sequence output bits.

The file is not executable C logic. Its public surface is a large set of `#define` constants named in the pattern:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

The paired constants let driver code pack and unpack hardware register fields with normal bitwise operations, for example `(value & FIELD_MASK) >> FIELD__SHIFT` when reading or `(field << FIELD__SHIFT) & FIELD_MASK` when writing.

## APIs and Consumers

This chunk exports register-field constants for AMD display code that includes `dce/dce_11_0_sh_mask.h`. Visible repository consumers include DCE 11.0 display, GPIO, IRQ, timing generator, compressor, memory input, OPP, AUX, link encoder, audio, clock manager, resource, and Polaris BACO code.

Major API families visible in this line range:

- Include guard: `DCE_11_0_SH_MASK_H`.
- Display pipe/DCFE power gating: `PIPE0_PG_*`, `PIPE1_PG_*`, `PIPE2_PG_*`, `DCFEV0_PG_*`, `DCPG_INTERRUPT_*`, `DC_PGFSM_*`, `DC_PGCNTL_*`.
- Backlight and adaptive backlight management: `BL1_PWM_*`, `DC_ABM1_*`, `ABM_TEST_DEBUG_*`.
- CRTC timing and synchronization: `CRTC_H_*`, `CRTC_V_*`, trigger, flow-control, stereo, status, snapshot, interrupt, update-lock, test-pattern, CRC, static-screen, 3D-structure, and GSL registers.
- Analog DAC and performance monitor fields: `DAC_*`, `PERFCOUNTER_*`, `PERFMON_*`.
- DCCG/display clocking: `REFCLK_*`, `DPREFCLK_*`, `DCCG_*`, pixel-rate controls for CRTC0-5, DP DTO phase/modulo registers, soft reset, symbol-clock enables, audio DTO fields, PLL reserved words, and debug/test clock fields.
- Display memory interface and virtualization: `DMIF_*`, `PIPE*_ARBITRATION_CONTROL3`, `PIPE*_MAX_REQUESTS`, `DVMM_*`, `LOW_POWER_TILING_CONTROL`, `MCIF_*`, `RBBMIF_*`.
- DCI power, reset, and debug controls: `DCI_MEM_PWR_*`, `DCI_CLK_*`, `DCI_SOFT_RESET`, `DCI_MISC`, `DCI_DEBUG_CONFIG`, `PIPE*_DMIF_BUFFER_CONTROL`.
- Digital I/O and PHY setup: `DC_GENERICA/B`, `DC_PAD_EXTERN_SIG`, `DC_REF_CLK_CNTL`, `UNIPHY[A-G]*`, `UNIPHYLPA/B*`, `UNIPHY_IMPCAL_*`, `AUXP_IMPCAL`, `AUXN_IMPCAL`, `DCIO_IMPCAL_*`, `DC_PINSTRAPS`, `DC_DVODATA_CONFIG`.
- Panel power/backlight sequencing and DCIO synchronization/debug: `LVTMA_PWRSEQ_*`, `BL_PWM_*`, `DCIO_GSL_*`, `DC_GPU_TIMER_*`, `DCIO_CLOCK_CNTL`, `DCIO_DEBUG*`, `DCIO_SOFT_RESET`, `DCIO_DPHY_SEL`.
- GPIO register fields: `DC_GPIO_GENERIC_*`, `DC_GPIO_DVODATA_*`, `DC_GPIO_DDC1` through `DC_GPIO_DDC6`, `DC_GPIO_DDCVGA_*`, `DC_GPIO_SYNCA_*`, `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, and the beginning of `DC_GPIO_PWRSEQ_*`.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is in consumers that include the header and use the constants to construct register read/modify/write sequences.

Typical consumer flow implied by these definitions:

- Select a register address from a companion `*_offset.h` or register-address header.
- Use `*_MASK` to isolate a field or clear the field before update.
- Use `*__SHIFT` to align logical values into or out of the register bit position.
- Write the resulting 32-bit value through AMD display register helpers.
- Poll status fields such as `*_POWER_STATUS`, `*_UPDATE_PENDING`, `*_INT_STATUS`, `*_PWR_STATE`, `*_FIFO_ERROR`, `*_FAULT_STATUS`, or GPIO `*_Y` input/readback fields.

Register naming also implies state-machine sequences in consumers: power-gate config/enable/status, interrupt mask/clear/status, CRTC update lock and double-buffer pending checks, backlight/panel power sequencing, memory power force/disable/status, soft reset asserts/deasserts, clock gate controls, HPD/DDC GPIO muxing, and PHY impedance calibration.

## State Encoded

The chunk encodes hardware state layout, not software variables. Important state surfaces include:

- Power state: pipe/DCFE power-force, power-gate, desired/requested power state, PGFSM status, DCI memory power force/disable/mode/status, DVMM PTE memory power state, DCCG/DCI soft-reset bits.
- Interrupt state: DCPG power up/down, CRTC vertical/update/snapshot/trigger/GSL/static-screen, DAC autodetect, perfmon/perfcounter, SMU/DC events, and GPIO-related HPD state.
- Timing state: horizontal/vertical totals, blanking, sync start/end/polarity, V total min/max control, frame/line counters, stereo/3D flags, snapshot positions, CRC windows, and test-pattern configuration.
- Display quality/backlight state: ABM histogram/luma/ACE coefficients and thresholds, BL PWM duty/period/update-lock fields, LVTMA power-sequence delays and pin states.
- Clocking state: reference/display/symbol clock gate disables, pixel-rate source and DTO enables for CRTC0-5, audio DTO source/phase/module, microsecond/millisecond dividers, DCCG performance counters.
- Memory-interface state: DMIF address config, arbitration, VMID assignment, request limits, underflow/status, DVMM fault/PTE controls, MCIF translation/cache/write-combine controls, RBBMIF timeout and client masks.
- PHY/link/GPIO state: UNIPHY link control and channel crossbar fields, impedance calibration controls/status, AUX calibration, pinstraps, DVO data mapping, generic/DDC/HPD/genlock/power-sequence GPIO mask/A/EN/Y fields.

Most fields fit in 32-bit register values. Full-register fields use `0xffffffff`; packed fields commonly use 1-bit flags, 2-4 bit selectors, 8/10/12/14/16-bit counters, or high-bit lock/status flags.

## Dependencies

This header depends on the generated DCE 11.0 register map being consistent across the corresponding address headers and driver code:

- Companion register address/offset headers identify the actual MMIO register addresses. This file only supplies field masks and shifts.
- Consumer code depends on the exact macro naming convention. A field name typo or changed suffix breaks compile-time references.
- Register helper macros/functions in AMD display and power-management code depend on masks being contiguous and shifts matching the least-significant set bit.
- The constants are tied to DCE 11.0 ASIC hardware. Reusing them for other DCE/DCN generations is only safe when the register layout is documented as compatible.
- The file-level include guard prevents double inclusion but does not protect against conflicting macro names from other ASIC-generation headers included in the same translation unit.

## Risks and Edge Cases

- This is generated hardware contract data. A wrong mask or shift can compile cleanly while programming the wrong hardware bits, causing display bring-up failures, missed interrupts, power-gating hangs, clock misconfiguration, memory-interface faults, or broken GPIO/DDC/HPD behavior.
- Many fields are write-one-to-clear, lock, pending, force, status, or reset bits by convention in their names. The header does not encode access type, reset value, side effects, or ordering constraints; consumers must get those from hardware docs or existing driver sequencing.
- Several macro names contain doubled semantic suffixes such as `*_MASK_MASK` when the register field itself is named `*_MASK`. Consumers must use the full generated name exactly.
- Repeated pipe/link families are easy to mix up: CRTC0-5, DP_DTO0-5, PIPE0-7, UNIPHY A-G, low-power UNIPHY LPA/LPB, DDC1-6, and HPD1-6 fields have similar layouts but not always identical bit positions.
- Full-register `0xffffffff` masks require unsigned 32-bit handling in consumers. Sign extension or narrower integer types would corrupt comparisons and shifts.
- The chunk includes many reserved/debug registers and test debug index/data windows. These may be hardware-private or unsafe outside diagnostic paths.
- The line range ends in the middle of a logical register definition. `DC_GPIO_PWRSEQ_Y` has only `BLON`, `DIGON`, and `ENA_BL` fields visible in this chunk; `VSYNC_IN` and `HSYNC_IN` follow immediately after the chunk boundary.

## Unresolved Cross-Chunk References

- `DC_GPIO_PWRSEQ_Y` continues after line 4132 with `DC_GPIO_VSYNC_IN` and `DC_GPIO_HSYNC_IN` fields at lines 4133-4136.
- `DC_GPIO_PAD_STRENGTH_*` begins after this chunk, so GPIO electrical drive-strength definitions are not covered here.
- Later portions of this same header contain additional DCE 11.0 register field families not visible in this chunk, likely including more DCIO, encoder, AUX, audio, HDMI/DP, and related display blocks.
- This chunk cannot validate whether every `_MASK` has a corresponding `__SHIFT` later in the full file; the visible chunk itself uses the expected paired pattern except where the line boundary cuts a register family.
- The actual register offsets, access modes, reset values, and sequencing requirements are outside this chunk and must be resolved from companion generated headers, hardware docs, and the driver source that includes this file.
