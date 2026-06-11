## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

**Purpose:** Partial view of an AMD DCN 3.5.1 ASIC register field header. It defines C preprocessor constants for register bit shifts and masks, used by AMDGPU display code to read, write, and compose MMIO register fields safely.

**Important symbols/configuration:** The visible chunk contains `_SHIFT` and `_MASK` macros for several hardware blocks:

- `DC_GPIO_AUX_CTRL_*`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`: AUX/DDC/HPD GPIO electrical controls, receiver enable, pull-up enable, comparator selection, slew/spike settings, AUX/I2C pad controls, power-good status.
- `DCIO_UNIPHY[1-4]_UNIPHY_MACRO_CNTL_RESERVED*`: large runs of reserved full-width `0xFFFFFFFFL` masks, one per reserved macro-control register.
- `PWRSEQ0_*` and `PWRSEQ1_*`: panel power sequencing GPIO enables, control/mask/A/Y state fields, panel power sequence control/state/delays, backlight PWM control, PWM period, register lock, reference dividers, and spare registers.
- `DSC_TOP[0-2]_*`, `DSCCIF[0-2]_*`, `DSCC[0-2]_*`: Display Stream Compression clock gating, input interface config, DSC slice/PPS parameters, rate-control thresholds, range QP/BPG settings, memory power control, error counters, fullness counters, and interrupt/status fields.
- `DC_PERFMON17_*`, `DC_PERFMON18_*`, beginning of `DC_PERFMON19_*`: display performance monitor counter control, state, counter-off interrupt, counted value, high/low readback fields.

**Dependencies:** This chunk has no functions, includes, structs, or runtime dependencies visible. It depends structurally on consumers knowing the corresponding register address macros from companion ASIC register headers. The naming convention implies use with AMD display register access helpers that combine `REG_FIELD`, `REG_SET`, `REG_GET`, or similar macros, but those helpers are not visible in this prompt.

**Integration role:** These macros are ABI/binary-tooling-relevant because they encode hardware register layout. Driver code can use the masks and shifts to program panel power, backlight PWM, AUX/DDC/HPD behavior, DSC compression programming, interrupt handling, memory power state control, and display perf counters without hardcoding bit positions inline.

**Risks:** Incorrect constants here can directly misprogram hardware: wrong GPIO or HPD electrical settings may break connector detection or AUX/I2C communication; wrong power-sequence delays or polarity bits may affect embedded panels/backlight; wrong DSC PPS fields can corrupt compressed display output; wrong interrupt/status masks can miss or falsely acknowledge error conditions. The repeated per-instance blocks (`PWRSEQ0/1`, `DSCC0/1/2`, `DC_PERFMON17/18/19`) are especially copy-pattern-heavy, so off-by-instance naming mistakes are a realistic maintenance risk. Reserved full-width masks should be treated carefully because writing reserved registers or fields may be unsafe unless a caller has hardware-specific guidance.

**Study notes:** The file is declarative register metadata, not executable logic. Read each macro name as `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`. Multi-bit fields pair a shift with a mask, for example DSC PPS fields such as `BITS_PER_PIXEL`, `PIC_WIDTH`, `SLICE_HEIGHT`, and RC threshold/range fields. Single-bit controls use one-bit masks at the shifted position. The visible chunk starts in the middle of a prior definition and ends in the middle of `DC_PERFMON19_`, so any complete-file conclusions, include guards, generation source, or surrounding register address definitions are outside this view.
