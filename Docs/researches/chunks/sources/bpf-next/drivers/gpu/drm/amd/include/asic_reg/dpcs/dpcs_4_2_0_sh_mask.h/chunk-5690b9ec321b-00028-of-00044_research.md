## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DPCS 4.2.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, mostly 16-bit fields, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The file content shown is data-only: no functions, structs, includes, or executable logic are visible.

Important symbol groups visible:

- `DPCSSYS_CR3_SUP_DIG_*`: supervisor digital controls for overrides, ASIC inputs, PLL A/B configuration, HDMI/div clocks, bandgap, ref clock, RTUNE, analog status, and override outputs.
- `DPCSSYS_CR3_SUP_ANA_*`: supervisor analog controls for prescaler, RTUNE, bandgap, MPLLA/MPLLB miscellaneous controls, override controls, ATB measurement, PLL charge pump and tuning fields.
- `DPCSSYS_CR3_SUP_DIG_MPLLA_*` / `MPLLB_*`: parallel MPLL A/B power-control, status, calibration, timer, DAC, spread-spectrum, and analog override fields.
- `DPCSSYS_CR3_LANE0_*` and start of `DPCSSYS_CR3_LANE1_*`: per-lane TX/RX override, ASIC input/output, power-state, timing, DCC DAC, clock alignment, LBERT, RX statistics/match counters, and analog TX fields.

Dependencies are only the C preprocessor constants visible here. Integration is through other driver code that can compose or extract hardware register fields using these masks and shifts. These definitions are part of the hardware/software ABI boundary: changing a mask, shift, or name can silently alter MMIO register programming.

Key risks:

- Constants encode hardware truth; manual edits are high risk unless regenerated from the authoritative register source.
- Many fields have paired value and override-enable bits, such as `*_OVRD_EN`; setting a value without the enable bit may have no effect.
- Reserved fields are explicitly masked. Callers should preserve reserved bits unless hardware documentation says otherwise.
- Repeated A/B PLL and lane0/lane1 patterns invite copy/paste mistakes.
- The chunk starts and ends mid-file, so include guards, earlier register families, and the full lane1/RX definitions are not visible.
- Some names contain apparent generated typos, e.g. `SHIFT_MASTER_LANE_ORVD_EN` and `ctr_rc_fiter`; consumers must use the exact emitted macro names.

Study notes: read each register block as a compact bit layout. The `__SHIFT` value is the low bit position, and the `_MASK` value is the already-positioned bitmask. Multi-register values are split across numbered fields, for example SSC peak/stepsize and TX timing fields. Lane and PLL sections are largely symmetric, so compare corresponding `MPLLA`/`MPLLB` or `LANE0`/`LANE1` blocks when tracing hardware programming paths.
