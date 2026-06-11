## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

Partial chunk of an AMD DRM ASIC register bitfield header. The visible code is entirely C preprocessor definitions for DPCS 4.2.0 register field shifts and masks, mostly for `DPCSSYS_CR0_LANE0` tail fields and extensive `DPCSSYS_CR0_LANE1` fields.

Purpose:
- Provides symbolic `__SHIFT` and `_MASK` constants for packed hardware registers.
- Supports register read/modify/write code elsewhere by naming bit positions and bit masks rather than using raw literals.
- The visible registers are 16-bit-wide fields represented with `0x....L` masks, commonly ending in reserved high bits.

Important symbols/configuration:
- Lane 0 visible tail: TX analog override/status fields such as `DIG_ANA_TX_OVRD_OUT`, TX termination, TX EQ override, TX DCC DAC override, TX power/measurement/ATB/misc/reserved fields.
- Lane 1 major groups:
  - ASIC lane/TX/RX override inputs and outputs: `DIG_ASIC_*_OVRD_*`.
  - ASIC pass-through signal views: `DIG_ASIC_TX_ASIC_IN_*`, `RX_ASIC_IN_*`, `*_ASIC_OUT_*`.
  - TX power control states/timing: `DIG_TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2`, `TX_PWRUP_TIME_*`, DCC DAC/bank controls.
  - RX power/VCO/CDR/adaptation: `DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_ADPTCTL_*`.
  - RX statistic/match counters: `DIG_RX_STAT_*`.
  - Analog TX/RX controls: `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, `ANA_TX_*`, `ANA_RX_CLK_*`.
- Naming convention encodes register, field, and operation:
  - `FOO__BAR__SHIFT` gives bit offset.
  - `FOO__BAR_MASK` gives unshifted bit mask in register position.
  - Reserved fields are explicitly represented, e.g. `RESERVED_15_8_MASK`, which helps preserve/avoid touching undefined bits.

Dependencies:
- No functions, structs, includes, or direct dependencies appear in this chunk.
- Consumers are expected to include this header and combine these macros with register access helpers from elsewhere.
- Correct use depends on matching address definitions in companion ASIC register headers, not visible here.

Integration role:
- This is ABI/binary-tooling-relevant hardware interface metadata: the constants define the layout expected by AMD GPU display/link PHY programming code.
- It likely participates in low-level driver sequences for DisplayPort/PHY lane power, calibration, loopback, CDR/VCO tuning, TX EQ, RX adaptation, statistics, and diagnostics.
- Because the file is macro-only, build impact is through compile-time constants and preprocessor symbol availability.

Risks:
- Bitfield mistakes are high impact: an incorrect shift/mask can write the wrong hardware bit and affect link training, power sequencing, calibration, or signal integrity.
- Many fields are overrides (`*_OVRD_EN`, `*_OVRD_OUT`, `*_OVRD_IN`); misuse can force hardware away from normal autonomous behavior.
- Reserved masks are visible throughout. Callers must avoid writing reserved bits unless hardware documentation explicitly requires it.
- Similar lane 0/lane 1 definitions are repetitive; copy/paste or generated-header drift could produce subtle lane-specific mismatches.
- The chunk starts and ends mid-file, so header guards, includes, earlier lane/register definitions, and trailing definitions are not visible.

Study notes:
- Treat this as generated or specification-derived register metadata, not hand-authored logic.
- When reading users, look for helpers that apply `REG_SET`, `REG_UPDATE`, or equivalent macros with these `_MASK`/`__SHIFT` symbols.
- For a field value, expected pattern is usually `(value << FIELD__SHIFT) & FIELD_MASK`.
- Pay special attention to control pairs such as `FIELD` plus `FIELD_OVRD_EN`; setting the value without the override-enable bit may have no effect.
- RX adaptation and calibration groups have many status/done bits (`ASM1_DONE`, `RX_VCO_CAL_DONE`, counters); polling logic elsewhere should preserve reserved bits and use masks exactly.
