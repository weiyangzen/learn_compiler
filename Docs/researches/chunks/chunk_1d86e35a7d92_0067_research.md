# Chunk Research: chunk_1d86e35a7d92_0067

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 161283-163658

## Scope

This chunk is a generated AMD DCN 3.2.0 shift/mask header region for `C20_PHY_CR3` lane PHY registers. It exports C preprocessor constants of the form `<register>__<field>__SHIFT` and `<register>__<field>_MASK`; it contains no functions, structs, runtime branches, data objects, or software-owned mutable state.

The range starts in the middle of `C20_PHY_CR3_LANE0_DIG_ANA_XF_RX_CTL_OVRD_OUT`, with only the later mask definitions for that register visible. It then completes the rest of the lane-0 analog RX transfer/override, calibration, status, and analog configuration register groups. At line 161918 the chunk transitions to `C20_PHY_CR3_LANE1` and covers lane-level ASIC override registers, lane-1 TX ASIC and analog interface fields, lane-1 RX ASIC override fields, RX power/VCO/CDR/LBERT/DPLL fields, and the beginning of RX adaptation control. The chunk ends mid-register at `C20_PHY_CR3_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_3__EYEHE_EN_MASK`; the remaining masks for that register continue after this range.

## Exported API Surface

The API surface is entirely macro definitions consumed by low-level AMD GPU display/PHY register access code. Within this range there are 167 visible register comment groups, roughly split between lane-0 RX analog definitions and lane-1 TX/RX digital/analog definitions. The local macro pattern is:

- `__SHIFT` macros: bit start positions for a field.
- `_MASK` macros: bit masks for extracting or programming a field.
- `RESERVED_*` fields: hardware-reserved bit ranges that are still represented in the generated register spec.

Major lane-0 RX analog families:

- `C20_PHY_CR3_LANE0_DIG_ANA_XF_RX_PWR_OVRD_OUT_0/1`: overrideable RX analog power, AFE, VREG, DCC, clock, CDR, deserializer, bleeder, word-clock, and misc controls.
- `RX_SIGDET_*`: signal-detect calibration enable plus high-frequency and low-frequency calibration tuning.
- `RX_VCO_OVRD_OUT_*`: CDR VCO enable/startup/counter/frequency tune override values and override enables.
- `RX_CAL_*`, `RX_VDAC_RANGE_SEL`, `RX_DAC_CTRL*`, and `RX_DCC_CAL_DAC_CTRL_RANGE`: RX calibration muxes, slicer calibration, VDAC range selection, DAC control, and DCC calibration DAC range controls.
- `RX_AFE_OVRD_IN_*`: ASIC-provided RX AFE override inputs for attenuation, VGA, CTLE, DFE taps, pole, enable, and calibration-related fields.
- `RX_SCOPE`, `RX_SLICER_CTRL`, `RX_ANA_IQ`, `RX_ANA_IQC_*`: scope/slicer controls and I/Q correction bypass/data override and adjustment-clock controls.
- `RX_ANA_LOOPBACK_CTRL`, `RX_ANA_AFE_UPDATE_EN`, and sample-select registers: loopback data, ANA clock selection, AFE update enables, and DFE/bypass/phase sample selection.
- `RX_TERM_CODE_*`, `RX_STAT_OUT_*`, `RX_STAT_IN_0`: RX termination override outputs and status fields for AFE, DFE, CDR, VCO, calibration, signal-detect, and equalization-derived values.
- `RX_ANA_CREG00` through `RX_ANA_CREG11` plus `RX_ANA_CREG0_OVRD` and `RX_ANA_CREG1_OVRD`: low-level analog configuration and measurement controls for calibration VDACs, slicer/common-mode controls, VREG/VCO settings, ring/reference overrides, loopback, termination, SLC/DFE/scope ranges, and reserved registers.

Major lane-1 TX/RX families:

- `C20_PHY_CR3_LANE1_DIG_ASIC_LANE_*`: lane loopback, transceiver mode, and ASIC-side lane status fields.
- `ASIC_TX_OVRD_IN_*`, `ASIC_TX_ASIC_IN_*`, `ASIC_TX_OVRD_OUT`, and `ASIC_TX_OVRD_MISC`: TX reset/clock/data/power-state/rate/width/MPLL/eq/termination/pre-emphasis override inputs, ASIC inputs, and override-misc selection fields.
- `TX_PWRCTL_*`: TX power-state configuration for P0, P0S, P1, and P2, TX power-up timing, control, and status.
- `TX_DCC_CTL_*`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_FIFO_CTL`, and `TX_LVL_CALC_STAT`: TX DCC calibration offsets/status, TX statistic counters, clock alignment status/control, LBERT pattern generation, FIFO controls, and level-calculation status.
- `ANA_XF_TX_*`: TX analog override outputs, termination-code overrides, DCC enables/configuration/calibration controls, equalization override/status fields, analog status input/output fields, and TX analog CREG00-05 plus override placeholders.
- `ASIC_RX_OVRD_IN_*`, `ASIC_RX_OVRD_SIGDET_IN`, `ASIC_RX_OVRD_VCO_IN`, and `ASIC_RX_OVRD_EQ_IN_*`: RX ASIC override inputs for clock/reset/rate/width/data path, signal detect, VCO, and equalization controls including CTLE/VGA/DFE/tap/eye/TGG settings.
- `ASIC_RX_ASIC_IN_*`, `ASIC_RX_CDR_VCO_ASIC_IN`, `ASIC_RX_EQ_ASIC_IN_*`, `ASIC_RX_ASIC_OUT_0`, and `ASIC_RX_OVRD_MISC`: RX ASIC-side inputs/outputs, CDR/VCO status, equalization status, and override misc selection.
- `RX_PWRCTL_*`: RX power-state P0/P0S/P1/P2 configuration, RX power-up timing, control bits, and status.
- `RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields including FSM state, calibration done, counter results, and correction/up indicators.
- `RX_LBERT_*`, `RX_CDR_*`, and `RX_DPLL_*`: RX LBERT mode/error counter, CDR phase/frequency gain and SSC controls/status, DPLL frequency, and upper/lower frequency bounds.
- `RX_ADPTCTL_ADPT_CFG_0/1/2/3`: beginning of RX adaptation configuration for top/wait/toggle counts, CTLE pole override, DFE T1 disable, automatic GLCM, TGG patterns, and CTLE/VGA/ATT/DFE/eye/TGG enables. `ADPT_CFG_3` is incomplete in this chunk.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time and table-driven:

1. DCN 3.2 code includes this shift/mask header together with `dcn_3_2_0_offset.h`.
2. Register-table macros token-paste register and field names into `__SHIFT` and `_MASK` constants.
3. Runtime register helpers use the paired offset, shift, and mask values to pack writes or unpack reads for MMIO/indirect register access.

For this chunk specifically, the field names describe low-level PHY lane state. They are likely consumed through PHY/DMUB/driver register programming paths rather than by direct source references to every generated macro. A repository search outside this generated header finds direct include sites for the paired DCN 3.2 offset and shift/mask headers in `amdgpu/gmc_v11_0.c`, `display/dmub/src/dmub_dcn32.c`, `display/dc/resource/dcn32/dcn32_resource.c`, DCN 3.2 GPIO code, IRQ service, and clock manager code.

## State Represented

The macros in this range describe hardware-visible state for two adjacent CR3 PHY lanes:

- Lane-0 RX analog control state: RX analog power enables, clocking, CDR/deserializer/AFE controls, signal-detect calibration, VCO tune/startup/counter controls, calibration mux and DAC programming, VDAC ranges, AFE trim/termination, slicer and scope selection, IQ correction, loopback, sample selection, and analog CREG tuning values.
- Lane-0 RX observed status state: AFE/DFE/CTLE/VGA/ATT status fields, VCO/CDR status, signal-detect values, calibration DAC status, termination code status, equalization-related output fields, and ASIC-fed RX status inputs.
- Lane-1 TX ASIC-facing state: lane loopback/transceiver mode, TX reset/ready/data/power/rate/width/MPLL/equalization/termination overrides, TX power state and power-up timing, TX clock alignment, DCC calibration, statistics, LBERT patterning, FIFO behavior, and analog TX output/status/CREG state.
- Lane-1 RX ASIC-facing state: RX override inputs for rate/width/reset/data/power, signal detect, VCO, equalization and adaptation knobs, RX ASIC status inputs/outputs, RX power state/timing/control/status, VCO calibration state, CDR/DPLL state, LBERT error counting, and adaptation FSM configuration.

Most masks are 16-bit register fields (`0x0001L` through `0xFFFFL`), matching the PHY lane register style in this region. Several fields are multi-bit control values packed next to single-bit override-enable fields, so the shift/mask pairing is required to avoid overwriting adjacent controls.

## Dependencies and Integration

This chunk depends on the generated naming contract shared with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, which provides the register offsets for the same `C20_PHY_CR3_LANE*` register names. The shift/mask header is not useful alone; consumers need the matching address/offset definitions and the register access helpers used by AMDGPU/DC display code.

Visible repository include sites for `dcn_3_2_0_sh_mask.h` include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`

The direct source references to these exact `C20_PHY_CR3_LANE0/1` symbols are mostly in the generated offset and shift/mask headers themselves, suggesting that downstream use may rely on generated register lists, indirect register programming, firmware-facing tables, or hardware bring-up/debug paths rather than handwritten per-field references in this subset.

## Risks

- These definitions are hardware ABI. A bad shift or mask can silently program the wrong PHY lane bits, affecting link bring-up, clock/data recovery, signal detect, equalization, VCO calibration, TX drive/equalization, RX adaptation, or power sequencing.
- The chunk starts and ends mid-register. A merged report must not treat `RX_CTL_OVRD_OUT` or `RX_ADPTCTL_ADPT_CFG_3` as fully covered by this chunk alone.
- Override-value and override-enable fields are densely interleaved. Confusing the value bit with its enable bit can force unintended analog behavior or prevent an intended override from taking effect.
- Reserved masks are generated alongside live fields. Code that writes raw masks instead of field-specific helpers could accidentally touch reserved hardware bits.
- Lane duplication raises drift risk. Lane-1 blocks should generally align with corresponding lane-0 blocks elsewhere in the file unless the ASIC register spec intentionally differs. This chunk contains the tail of lane-0 RX analog definitions and the beginning/middle of lane-1 definitions, so cross-lane validation requires adjacent chunks.
- PHY power and timing fields (`TX_PWRCTL_*`, `RX_PWRCTL_*`, `RX_VCOCAL_*`) are sequencing-sensitive. Incorrect constants can cause intermittent link training or wake/power-state failures that may not be caught by build-time checks.
- `LBERT`, CDR, DPLL, and adaptation controls are diagnostic/tuning-heavy. Wrong constants may only appear under test modes, compliance workflows, or marginal signal conditions.

## Unresolved Cross-Chunk References

- Previous chunk: contains the comment and shift definitions for `C20_PHY_CR3_LANE0_DIG_ANA_XF_RX_CTL_OVRD_OUT` plus the first two masks (`RX_ANA_DIV16P5_CLK_EN*`). This chunk starts at `RX_ANA_DATA_RATE_MASK`.
- Previous chunk: contains earlier lane-0 `C20_PHY_CR3` ASIC/TX/RX digital register families needed to summarize all lane-0 behavior and compare it structurally with the lane-1 definitions visible here.
- Next chunk: contains the remaining masks for `C20_PHY_CR3_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_3` (`EYEHO_EN`, `TGG_EN`, `ESL_TWICE_DSL`) and continues into `ADPT_CFG_4` and later lane-1 RX adaptation/analog RX definitions.
- Whole-file merge should pair every visible `C20_PHY_CR3_LANE*` shift/mask group with matching offset macros in `dcn_3_2_0_offset.h`, especially for low-level PHY fields that may be accessed indirectly or from generated tables.
- Whole-file merge should verify whether the `C20_PHY_CR3` lane blocks are used by display core, DMUB firmware interface code, low-level amdgpu register programming, or only retained as generated ASIC register coverage in this subset.
