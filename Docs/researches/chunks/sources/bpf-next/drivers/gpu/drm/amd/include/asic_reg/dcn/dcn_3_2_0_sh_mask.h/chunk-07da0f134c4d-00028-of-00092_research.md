## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated C preprocessor register-field map for DCN 3.2.0 PHY blocks. It defines `__SHIFT` and `__MASK` macros for packed bitfields, not executable logic. The visible slice is dominated by `C20_PHY_CR0_LANE2_*` receive-path controls/status and then transitions into `C20_PHY_CR0_LANE3_*` transmit-path controls/status.

Important symbol families in this chunk:
- Lane 2 RX equalization and overrides: `DIG_ASIC_RX_EQ_ASIC_IN_*`, `DIG_ASIC_RX_OVRD_EQ_IN_*`, `DIG_ASIC_RX_OVRD_MISC`.
- Lane 2 RX power-state sequencing: `DIG_RX_PWRCTL_RX_PSTATE_P0/P0S/P1/P2`, `RX_PWRUP_TIME_*`, `RX_CTL`, `RX_STATUS`.
- Lane 2 RX calibration/adaptation: `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_ADPTCTL_*`, `DIG_RX_IQC_*`.
- Lane 2 RX observability/statistics: `DIG_RX_LBERT_*`, `DIG_RX_STAT_*`, `DIG_ANA_XF_RX_STAT_*`.
- Lane 2 analog override/programming: `DIG_ANA_XF_RX_*`, including AFE, slicer, VCO, DAC, loopback, term-code, and many `ANA_CREGxx` registers.
- Lane 3 TX begins here with lane override, TX override inputs/outputs, TX ASIC inputs/outputs, TX power-state timing, DCC, stats, clock-align, LBERT, FIFO, and analog override blocks: `C20_PHY_CR0_LANE3_DIG_*`.

Dependencies and integration role:
- Depends only on the C preprocessor and consumers that assemble register values with these masks/shifts.
- The header’s role is ABI-like: it gives stable bit positions for low-level DRM/AMDGPU register programming of DCN 3.2.0 PHY lanes.
- It is useful only in combination with code that reads/writes the corresponding hardware registers; this file itself contains no accessors, validation, or semantics beyond field layout.

Risks visible in this chunk:
- Reserved bits are pervasive (`RESERVED_*` fields everywhere); writers must preserve/reset them correctly.
- The naming surface is huge and repetition-heavy, making copy/paste mistakes likely across lanes and power states.
- There is at least one suspicious inconsistency in the visible text: `C20_PHY_CR0_LANE2_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN__SHIFT/MASK` uses `P0` in an otherwise `P2` block, which may be intentional generation output or a typo worth cross-checking.
- Override patterns commonly split value and enable bits; setting a value without the paired `_OVRD_EN` bit likely has no effect.
- This chunk is partial and truncated mid-definition at `C20_PHY_CR0_LANE3_DIG_ANA_XF_TX_ANA_DCC_CONFIG__TX_ANA_DCC_DSQ...`, so downstream fields in that register are not visible here.

Study notes:
- Read these macros by register group, not linearly; each `//<register>` comment starts a self-contained bitfield map.
- The consistent contract is `FIELD__SHIFT` for bit offset and `FIELD_MASK` for the raw field mask in register position.
- For RX bring-up/tuning, the most meaningful clusters here are `RX_PWRCTL`, `RX_VCOCAL`, `RX_CDR`, `RX_ADPTCTL`, and `RX_STAT`.
- For TX bring-up on lane 3, the early high-signal clusters are `TX_PWRCTL`, `TX_DCC_CTL`, `TX_CLK_ALIGN`, and `ANA_XF_TX_OVRD_OUT_*`.
- Because this is generated metadata, correctness review should focus on naming consistency, lane/state mismatches, and reserved-bit hygiene rather than algorithmic behavior.
