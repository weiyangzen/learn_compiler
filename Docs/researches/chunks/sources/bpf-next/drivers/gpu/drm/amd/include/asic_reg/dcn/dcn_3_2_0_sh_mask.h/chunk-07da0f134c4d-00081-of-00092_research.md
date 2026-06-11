## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register bitfield header. It defines `_SHIFT` and `_MASK` macros for many 16-bit register fields under the `C20_PHY_CR4_LANE1_DIG_*` namespace, covering PHY CR4 lane 1 digital TX/RX control, override, calibration, status, adaptation, and statistic registers.

Important symbol groups visible here:

- TX ASIC/override fields: `C20_PHY_CR4_LANE1_DIG_ASIC_TX_OVRD_IN_*`, `TX_ASIC_IN_*`, `TX_ASIC_OUT`, `TX_OVRD_MISC`.
- TX power and timing: `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2`, `TX_PWRUP_TIME_0..5`, `TX_CTL`, `TX_STATUS`.
- TX calibration/stat/debug: `TX_DCC_CTL_*`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_FIFO_CTL`.
- TX analog interface fields: `ANA_XF_TX_OVRD_OUT_*`, `TX_TERM_CODE_*`, `TX_ANA_DCC_*`, `TX_STAT_EQ_*`, `TX_ANA_CREG00..05`, `TX_ANA_CREG*_OVRD`.
- RX ASIC/override fields: `ASIC_RX_OVRD_IN_*`, `RX_OVRD_SIGDET_IN`, `RX_OVRD_VCO_IN`, `RX_OVRD_EQ_IN_*`, `RX_ASIC_IN_*`, `RX_ASIC_OUT_0`.
- RX power/VCO/CDR: `RX_PWRCTL_RX_PSTATE_*`, `RX_PWRUP_TIME_*`, `RX_CTL`, `RX_STATUS`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`.
- RX adaptation/statistics: `RX_ADPTCTL_ADPT_CFG_*`, `RST_ADPT_CFG`, status macros for ATT/VGA/CTLE/DFE taps, DFE VDAC offset registers, SSM configuration/status, `RX_STAT_*`.
- RX analog interface/calibration: `ANA_XF_RX_CTL_OVRD_OUT`, `RX_PWR_OVRD_OUT_*`, `RX_SIGDET_*`, `RX_VCO_OVRD_OUT_*`, `RX_CAL_*`, `RX_VDAC_RANGE_SEL`, ending mid-definition at `C20_PHY_CR4_LANE1_DIG_ANA_XF_RX_DAC_CTRL__RESERVE`.

Each field is represented by a pair such as `...__FIELD__SHIFT` and `...__FIELD_MASK`. The masks are mostly 16-bit values with `L` suffixes, and many registers include explicit `RESERVED_*` masks. Override registers commonly pair a value field with an `*_OVRD_EN` bit, so code using them must set both the desired value and its enable bit.

Dependencies are purely preprocessor-level in this chunk: no includes, types, functions, or inline helpers are visible. Its integration role is to provide ABI-relevant hardware register layout constants for lower-level AMD display/PHY code that reads or writes packed register fields.

Risks and gotchas:

- This is hardware-layout data; incorrect shift/mask use can silently program the wrong PHY bit.
- Many fields are power, reset, PLL, CDR, DCC, signal-detect, and equalization controls, so misuse may affect link bring-up, calibration, or stability.
- Reserved fields are defined but should normally be preserved unless the programming sequence explicitly requires otherwise.
- The chunk starts and ends mid-file; the final `RX_DAC_CTRL` section is incomplete in the prompt.
- A few names look mechanically generated or potentially typo-prone, such as `NUN_BIN_STEPS`, and `RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN`, where the field name uses `P0` inside a `P2` register. These should be treated as source-of-truth only after checking the full generated register spec or adjacent generated headers.
