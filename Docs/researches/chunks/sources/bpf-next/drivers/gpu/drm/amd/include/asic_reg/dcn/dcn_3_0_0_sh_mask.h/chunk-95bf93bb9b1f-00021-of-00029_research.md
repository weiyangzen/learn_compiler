## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 3.0.0 display hardware. It defines only preprocessor constants, following the standard `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pattern used to pack/unpack MMIO register fields. The visible slice starts mid-block in `LVTMA_PWRSEQ_DELAY2` and ends mid-block in `DSCC2_DSCC_PPS_CON...`, so it is a partial mechanical excerpt rather than a self-contained logical unit.

Important symbol groups visible here:
- Backlight / panel power sequencing: `LVTMA_PWRSEQ_DELAY2`, `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, `BL_PWM_GRP1_REG_LOCK`.
- DCIO / reset / genlock: `DCIO_GSL_GENLK_PAD_CNTL`, `DCIO_GSL_SWAPLOCK_PAD_CNTL`, `DCIO_SOFT_RESET`.
- GPIO control banks under `dce_dc_dcio_dcio_chip_dispdec`: generic GPIOs, DDC/AUX pads (`DC_GPIO_DDC1..6_*`, `DC_GPIO_DDCVGA_*`), genlock/swaplock, HPD, power-sequencing GPIOs, pad strength, AUX analog tuning, pullup/rx enable, and TX12 routing. These macros expose masking, pull-up, receive-select, polarity, slew, spike-reject, voltage/tuning, and I2C/AUX mode bits.
- DSC blocks for instances 0, 1, and partially 2: `DSC_TOPx_*`, `DSCCIFx_*`, `DSCCx_*`, including PPS programming fields, interrupt/status bits, memory power control, error metrics, and rate-buffer fullness counters.
- Performance monitor blocks tied to DSC instances: `DC_PERFMON21_*` and `DC_PERFMON22_*`.

Dependencies and integration role:
- This header does not execute logic itself; it is data for low-level display driver code that reads/writes ASIC registers.
- The `addressBlock:` comments partition macros by hardware IP block, which is useful when mapping a driver callsite to the relevant register domain.
- The repeated per-instance naming (`0/1/2`, `21/22`) suggests driver code can program multiple identical hardware blocks by swapping register bases while reusing the same field semantics.

Risks visible from the chunk:
- These constants are extremely correctness-sensitive: a wrong `SHIFT`/`MASK` pair can silently program the wrong hardware bits.
- Large repeated sections for DSC0/1/2 and DDC1..6 increase copy/paste drift risk; review should compare instance parity when debugging.
- Some names are slightly irregular, such as `DC_GPIO_PWRSEQ_Y__DC_GPIO_VSYNC_IN__SHIFT` / `__HSYNC_IN__SHIFT` lacking the `_Y` infix found in neighboring names, so consumers must trust exact macro spelling rather than pattern-match loosely.
- Because the chunk is truncated at both ends, any audit of completeness or adjacent register definitions needs the surrounding chunks.

Study notes:
- Treat this file as an ABI surface for the hardware register layout; changes here can affect every caller that composes MMIO values.
- The DSC PPS config series (`DSCCx_DSCC_PPS_CONFIG0..22`) is the densest part of the chunk and appears to mirror DSC picture parameter set structure directly.
- For understanding usage, follow one register family at a time: `*_CONFIG*` for programming, `*_STATUS` / interrupt-control for health, then `*_MEM_POWER_CONTROL` / perfmon for runtime diagnostics.
