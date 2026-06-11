## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial header chunk defining `__SHIFT` and `__MASK` macros for DCN 3.2.0 PHY control/status registers. This slice is dominated by `C20_PHY_CR4_*` bitfields for lane-scoped RX/TX analog and digital controls, so its purpose is to give register-programming code symbolic access to packed hardware fields instead of hard-coded bit math.

Important visible symbol families:
- `C20_PHY_CR4_LANE2_DIG_RX_ADPTCTL_*`: RX adaptation/DFE/SSM/DCC tuning fields such as slicer controls, VDAC offsets, CTLE/DFE saturation, reset, and fast-settle flags.
- `C20_PHY_CR4_LANE2_DIG_RX_STAT_*`: RX statistics/pattern-match/sample-count control and counters, including `MATCH_CTL*`, `STAT_CTL*`, `SMPL_CNT*`, and shadow/count registers.
- `C20_PHY_CR4_LANE2_DIG_RX_IQC_*` and `DIG_ANA_XF_RX_*`: IQ calibration, analog override, power, VCO, scope, slicer, DAC, term-code, and status registers for the RX side.
- `C20_PHY_CR4_LANE3_DIG_ASIC_TX_*`, `DIG_TX_PWRCTL_*`, `DIG_TX_DCC_CTL_*`, `DIG_TX_STAT_*`, `DIG_TX_CLK_ALIGN_*`, `DIG_TX_LBERT_*`, `DIG_TX_FIFO_CTL_*`: lane-3 TX override, power-state sequencing, DCC calibration, stats, clock alignment, pattern generation, and FIFO control.
- `C20_PHY_CR4_LANE3_DIG_ANA_XF_TX_*` and `DIG_ASIC_RX_*`: TX analog override/status plus RX override/ASIC-facing EQ/config fields for lane 3.

Configuration pattern is consistent: each register field gets paired `__SHIFT` and `__MASK` macros, with many `*_OVRD_EN`/`*_OVRD_VAL` pairs and explicit `RESERVED_*` fields. That implies call sites are expected to preserve reserved bits and compose values carefully. Most masks are 16-bit-word scoped (`0xFFFFL`/submasks), reinforcing that this header is a bitfield map rather than behavioral logic.

Dependencies and integration role:
- This file is a pure definition layer with no functions or state.
- It is meant to be consumed by lower-level AMD DRM/DCN PHY programming code that reads/writes hardware registers and needs exact field encodings.
- It likely works alongside register-address headers and generic set/get-field helpers, but those helpers are not visible in this chunk.

Risks visible from the chunk:
- High risk of lane/register mixups: names differ only by lane number and sub-block (`LANE2` vs `LANE3`, `RX` vs `TX`, `ASIC_*` vs `ANA_XF_*`).
- Override programming is easy to misuse because many fields require both value and enable bits to be set coherently.
- Reserved-bit macros are everywhere; writing full words without masking can clobber undefined hardware behavior.
- The file appears machine-generated and repetitive, so transcription/copy errors in consumers are more likely than bugs in the header itself.

Study notes:
- Read by prefix, not linearly: `DIG_RX_ADPTCTL`, `DIG_RX_STAT`, `DIG_ANA_XF_RX`, `DIG_TX_PWRCTL`, `DIG_ANA_XF_TX`, `DIG_ASIC_RX`.
- Treat each register as a tuple of field-value macros plus one or more gate/trigger bits such as `START_*`, `*_UPDATE_EN`, `*_LOAD_CLK`, or `*_SELF_CLEAR_DISABLE`.
- For review/debug, pair every `__MASK` with its `__SHIFT` and watch for split multiword fields like sample counts, patterns, and extended load values.
