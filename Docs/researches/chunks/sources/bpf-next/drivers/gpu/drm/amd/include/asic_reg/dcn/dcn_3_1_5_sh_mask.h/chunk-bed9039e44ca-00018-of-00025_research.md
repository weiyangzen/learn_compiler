## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion covers DIO/DCIO/display PHY, GPIO/DDC/HPD/AUX, perfmon, UNIPHY reserved macro controls, and panel power sequencing/backlight PWM register fields.

Important symbol patterns:

- Each register field has paired macros:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Values are 32-bit bit positions or bitmasks, usually suffixed with `L`.
- Address block comments group register domains, including:
  - `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec`
  - `dce_dc_dcio_dcio_dispdec`
  - `dce_dc_dcio_dcio_chip_dispdec`
  - `dce_dc_dcio_dcio_uniphy{0..4}_dispdec`
  - `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`

Key covered areas:

- DIO power/clock/reset:
  - `DIO_MEM_PWR_STATUS`, `DIO_MEM_PWR_CTRL`, `DIO_MEM_PWR_CTRL2`
  - `DIO_CLK_CNTL`, `DIO_CLK_CNTL2`, `DIO_CLK_CNTL3`
  - `DIG_SOFT_RESET`, `DCIO_SOFT_RESET`
- Link encoder selection:
  - `DIO_LINKA_CNTL` through `DIO_LINKF_CNTL`
  - fields select encoder type and HPO HDMI/DP encoder routing.
- Display perf counters:
  - `DC_PERFMON18_PERFCOUNTER_*`
  - `DC_PERFMON18_PERFMON_*`
  - defines event selection, counter state, interrupt status/ack, run-enable, cvalue, high/low readback fields.
- DCIO/UNIPHY routing:
  - `DC_GENERICA`, `DC_GENERICB`
  - `UNIPHYA_LINK_CNTL` through `UNIPHYE_LINK_CNTL`
  - channel inversion, power sequence selection, and channel crossbar source fields.
- GPIO/DDC/HPD/AUX:
  - generic GPIO mask/A/EN/Y registers
  - DDC1-DDC5 and DDCVGA clock/data masks, enable, output, AUX mode, polarity, drive strength
  - HPD mask/A/EN/Y fields for HPD1-HPD6
  - AUX electrical tuning controls in `DC_GPIO_AUX_CTRL_0` through `_5`
- Panel power/backlight:
  - `PWRSEQ0_DC_GPIO_PWRSEQ_*`
  - `PWRSEQ0_PANEL_PWRSEQ_*`
  - `PWRSEQ0_BL_PWM_*`
  - fields configure panel enable/target state, DIGON/BLON polarity/override, power-up/down delays, PWM enable, fractional mode, period, update locking, and frame-start update behavior.
- UNIPHY reserved blocks:
  - `DCIO_UNIPHY{0..4}_UNIPHY_MACRO_CNTL_RESERVED{0..57}`
  - all visible reserved fields use shift `0x0` and mask `0xFFFFFFFFL`.

Dependencies and integration role:

- This header is intended to be included by AMDGPU/DCN C code that programs MMIO registers using symbolic field names.
- It depends on consumers pairing these masks/shifts with matching register address definitions from nearby ASIC register headers.
- It is ABI/binary-tooling relevant because incorrect masks or shifts directly alter hardware register programming behavior.

Risks:

- The chunk starts mid-definition, so the beginning of `DIO_MEM_PWR_STATUS` is incomplete here.
- Manual edits are high risk: duplicated names, off-by-one shifts, or wrong masks could silently misprogram display hardware.
- Several repeated register families differ only by suffix/index; copy-paste mistakes are hard to detect visually.
- Full-width reserved masks may be dangerous if used as writable fields without hardware guidance.
- Some field names include double `MASK_MASK`, e.g. `DIO_HDMI_RXSTATUS_TIMER_CONTROL__..._MASK_MASK`; this appears consistent with field naming but can confuse search or generated tooling.

Study notes:

- Treat this as hardware metadata, not hand-authored driver logic.
- To understand behavior, trace where macros such as `*_BL_PWM_*`, `DC_GPIO_DDC*`, `DIO_LINK*_CNTL`, or `DC_PERFMON18_*` are consumed by register write helpers.
- Compare shift/mask pairs mechanically: mask should correspond to field width at the listed shift.
- Preserve generated formatting and naming conventions if regenerating or validating this file.
