## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register field header: it defines `_SHIFT` and `_MASK` macros for C20 PHY CR1 lane registers. The visible region covers late `LANE0` TX analog status/control fields, extensive `LANE0` RX ASIC/analog/adaptation/CDR/VCO/statistics fields, then begins `LANE1` TX/lane fields before truncating.

Important symbol patterns:
- Each register block is introduced by a comment like `//C20_PHY_CR1_LANE0_DIG_RX_PWRCTL_RX_CTL`.
- Field macros follow:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Masks are mostly 16-bit register masks with `L` suffix, e.g. `0xFFFFL`, `0x8000L`.
- Domains visible include:
  - TX analog status/control: `TX_ANA_*`, EQ pre/post/main cursor, DCC, loopback, VBOOST, MPLL controls.
  - RX override and ASIC interface: `DIG_ASIC_RX_OVRD_*`, `DIG_ASIC_RX_ASIC_*`.
  - RX power states and timing: `RX_PWRCTL_RX_PSTATE_P0/P0S/P1/P2`, `RX_PWRUP_TIME_*`, `RX_CTL`, `RX_STATUS`.
  - RX VCO/CDR: `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_FREQ*`.
  - RX adaptation/equalization: `RX_ADPTCTL_ADPT_CFG_*`, DFE tap status, CTLE/VGA/ATT thresholds, slicer/VDAC offsets.
  - RX statistics/match counters: `RX_STAT_*`, sample counters, pattern match controls.
  - RX analog bridge/control: `ANA_XF_RX_*`, AFE overrides, calibration DAC controls, termination, loopback, IQC controls.
  - Start of `LANE1` lane/TX ASIC override and ASIC input fields.

Dependencies are implicit: this header provides raw constants for other AMD DRM display/PHY code that reads or writes DCN hardware registers. The chunk itself contains only preprocessor definitions, no functions, includes, types, or executable logic. Consumers are expected to combine masks and shifts with register-access helpers elsewhere.

Integration role: these macros are ABI/hardware-interface relevant. They encode the exact bit layout expected by the DCN 3.2 C20 PHY CR1 register map. Driver code can use them to preserve unrelated bits, construct field values, decode status registers, and program lane power, calibration, equalization, clock/data recovery, loopback, and diagnostic/statistics controls.

Risks and maintenance notes:
- Manual edits are high risk; one incorrect shift or mask can silently corrupt adjacent hardware fields.
- Reserved masks are explicitly defined and should usually be preserved unless hardware documentation says otherwise.
- Several visible names look irregular and deserve caution when using/searching: `RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN` appears under P2, and `SSM_CFG_1__NUN_BIN_STEPS` may be a spelling artifact. Treat these as source-of-truth names for compilation, but verify against generated register specs before semantic cleanup.
- The prompt begins and ends mid-file, so surrounding include guards, companion address definitions, lane replication, and generation metadata are not visible.

Study notes:
- Read these macros by register block first, not alphabetically.
- For a field value, the usual pattern is `(value << SHIFT) & MASK`; for extraction, `(reg & MASK) >> SHIFT`.
- Multi-bit fields are visible from mask width: e.g. `RX_ANA_DATA_RATE_MASK 0xE000L` with shift `0xd` is a 3-bit field.
- Override registers commonly pair `*_OVRD_VAL` with `*_OVRD_EN`; both must be considered for the override to take effect.
