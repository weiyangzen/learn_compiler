## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a partial view of an AMD DRM ASIC register bitfield header. It defines preprocessor macros for register field shifts and masks, mostly 16-bit fields, under the `DPCSSYS_CR1_LANE1_*` and `DPCSSYS_CR1_LANE2_*` naming families. The file appears to be hardware register metadata, not executable logic.

Important visible symbol patterns:

- `...__FIELD__SHIFT` gives the bit offset for a register field.
- `...__FIELD_MASK` gives the bit mask, usually with `L` suffix constants such as `0x00008000L`.
- Register blocks are introduced by comments such as `//DPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`.
- The visible chunk transitions from late `LANE1` definitions into extensive `LANE2` definitions.

Major visible register groups:

- Lane 1 receive statistic and analog override/status registers:
  `DPCSSYS_CR1_LANE1_DIG_RX_STAT_*`, `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, `ANA_TX_*`, `ANA_RX_*`.
- Lane 2 ASIC override/input/output registers:
  `DPCSSYS_CR1_LANE2_DIG_ASIC_*`.
- Lane 2 TX power, timing, DCC, clock alignment, and LBERT controls:
  `DPCSSYS_CR1_LANE2_DIG_TX_PWRCTL_*`, `DIG_TX_CLK_ALIGN_*`, `DIG_TX_LBERT_CTL`.
- Lane 2 RX power, VCO calibration, CDR/DPLL, adaptation, statistic, and analog override controls:
  `DPCSSYS_CR1_LANE2_DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_DPLL_*`, `DIG_RX_ADPTCTL_*`, `DIG_RX_STAT_*`, `DIG_ANA_RX_*`.

Dependencies are purely compile-time: consumers include this header to construct or decode register values using these masks and shifts. There are no functions, types, includes, or conditional compilation visible in this chunk. Integration is likely through AMDGPU display/link training, PHY, calibration, diagnostic, or register access code that reads/writes DPCS lane registers.

Risks:

- These constants encode hardware ABI. A wrong mask or shift can silently program the wrong hardware bit.
- Many fields are named `RESERVED`, `NC*`, or have override-enable pairs; callers must avoid writing reserved bits unless the hardware programming sequence explicitly requires it.
- Several controls affect reset, power, CDR/VCO calibration, equalization, loopback, signal detect, and TX/RX termination. Misuse can break link bring-up or diagnostics.
- The chunk starts and ends mid-file, so include guards, full lane coverage, register addresses, and surrounding generated context are not visible.

Study notes:

- Treat this as generated register schema data, not hand-authored driver logic.
- The repeated `LANE1`/`LANE2` structure is useful for comparing lane-equivalent fields.
- For usage research, search consumers by full macro prefixes such as `DPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_` or specific fields like `RX_VCO_CAL_DONE_MASK`.
- Pair `*_OVRD_EN_MASK` fields with their value fields; the value usually has no effect unless its override enable bit is set.
