# Chunk Research: chunk_df8c50499f56_0053

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 127238-129631

## Scope

This chunk is part of the generated DCN 3.2.0 ASIC register shift/mask header. The active address block inherited from earlier in the file is `c20_phy_cr2_rdpcspipecrind`. Within this range the file exports C preprocessor constants for C20 PHY CR2 lane 0 receive-side registers and C20 PHY CR2 lane 1 transmit-side registers.

The chunk contains 2,168 `#define` entries: 1,084 `__SHIFT` constants and 1,084 `_MASK` constants. It is mostly complete register blocks, but it starts in the middle of `C20_PHY_CR2_LANE0_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_2` and ends in the middle of `C20_PHY_CR2_LANE1_DIG_ANA_XF_TX_ANA_CREG05`.

## APIs And Exports

The public surface is macro-only. There are no functions, types, inline helpers, or executable statements in this chunk. Consumers include this header and use constants of the form:

- `REGISTER__FIELD__SHIFT` for the field bit offset.
- `REGISTER__FIELD_MASK` for the already-positioned bit mask.

The register families exported in this chunk include:

- Lane 0 RX VCO calibration and status: `RX_VCO_CAL_TIME_*`, `RX_VCO_STAT_*`, and the tail of `RX_VCO_CAL_CTRL_2`.
- Lane 0 RX link BERT and clock/data recovery: `RX_LBERT_*`, `RX_CDR_*`, and `RX_DPLL_*`.
- Lane 0 RX adaptation controls and status: `RX_ADPTCTL_ADPT_CFG_*`, reset/adaptation state, ATT/VGA/CTLE/DFE status, slicer offsets, DCC offsets, fast flags, and SSM/final-code registers.
- Lane 0 RX statistic collection: load values, match controls, statistic controls, sample counts, statistic counters, calibration compare clock control, stop controls, and shadow counters.
- Lane 0 RX IQ calibration and analog transfer controls: `RX_IQC_CTL_*`, `ANA_XF_RX_*` override, power, signal-detect, VCO, calibration, VDAC, DAC, AFE, scope, slicer, IQ, loopback, update, sampler, termination, status, and analog control registers.
- Lane 1 ASIC TX-side overrides and ASIC-facing status: `ASIC_LANE_OVRD_IN`, `ASIC_TX_OVRD_IN_*`, `ASIC_TX_OVRD_OUT`, `ASIC_LANE_ASIC_IN`, `ASIC_TX_ASIC_IN_*`, `ASIC_TX_ASIC_OUT`, and `ASIC_TX_OVRD_MISC`.
- Lane 1 TX power, DCC, statistics, clock alignment, BERT, level, FIFO, and analog transfer controls: `TX_PWRCTL_*`, `TX_DCC_CTL_*`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_LVL_CALC_STAT`, `TX_FIFO_CTL`, `ANA_XF_TX_*`, and analog CREG registers through the partial `ANA_CREG05`.

Representative fields indicate the intended hardware surfaces: reset/override gates, power-state selection, PLL/VCO timing, CDR frequency bounds, DFE/CTLE/VGA adaptation, DCC IDAC offsets, statistic counter selection, loopback, BERT patterns, TX clock alignment, TX request disable, analog bias/termination, and analog test bus selection.

## Control Flow

There is no runtime control flow in this chunk. The apparent ordering is generated register-order layout:

1. It continues lane 0 RX VCO calibration from a previous chunk.
2. It enumerates lane 0 RX calibration, adaptation, statistic, IQC, and analog-front-end field definitions.
3. It switches to lane 1 TX/ASIC definitions at `C20_PHY_CR2_LANE1_DIG_ASIC_LANE_OVRD_IN`.
4. It enumerates lane 1 TX override, power, statistic, BERT, FIFO, analog transfer, and analog CREG field definitions.
5. It stops before completing the final `C20_PHY_CR2_LANE1_DIG_ANA_XF_TX_ANA_CREG05` register.

Runtime behavior is supplied elsewhere by AMD display/GPU code that writes and reads registers using these masks and shifts. This header only supplies the bit layout metadata.

## State

The state represented here is hardware register state, not C storage. State groups visible in the chunk include:

- Calibration state: VCO calibration timing/done bits, DPLL frequency/bounds, DCC calibration DAC controls, calibration compare clocks, and RX/TX power-up timing.
- Link-training and analog adaptation state: CTLE/VGA/ATT/DFE enable/status, slicer levels, DFE tap values, adaptation reset/final-code fields, and SSM state.
- Override state: ASIC lane/TX override inputs, analog RX/TX override outputs, power override outputs, VCO override outputs, CREG override bits, loopback controls, and update-enable fields.
- Monitoring state: statistic match/control/counter fields, RX/TX status bits, LBERT error/count fields, clock alignment status, analog status-in/status-out fields, and equalization status.
- Power/request state: lane power-state fields, TX/RX clock enable/status, low-power-detect fields, request disable, data enable, reset/invert, and FIFO control.

Most constants are 16-bit masks with `L` suffixes because the C20 PHY lane registers in this section appear to be 16-bit indexed PHY registers. Wider fields are represented by contiguous masks such as `0xFFFFL`, while single-bit controls use one-hot masks.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Include guard and license appear earlier in `dcn_3_2_0_sh_mask.h`.
- The address block marker `c20_phy_cr2_rdpcspipecrind` appears before this chunk and applies to the current C20 PHY CR2 register sequence.
- Register address macros are expected to live in a companion offset header, not in this shift/mask file.
- Downstream code normally pairs these field macros with register offset macros and read/modify/write helper macros from AMDGPU/DC display code.

Known direct includes of `dcn_3_2_0_sh_mask.h` in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`

Spot checks for several C20 PHY macros in this range found definitions in this header but no direct in-tree C references under `sources/linux/drivers/gpu/drm/amd`; these constants may be reserved for generated tables, diagnostic paths, future enablement, or out-of-tree/firmware-facing tooling.

## Risks

- Boundary truncation risk: line 127238 starts after the `__SHIFT` definitions for `C20_PHY_CR2_LANE0_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_2`, and line 129631 ends before the last masks for `C20_PHY_CR2_LANE1_DIG_ANA_XF_TX_ANA_CREG05`. A per-file merge must combine adjacent chunks before reasoning about those two register blocks.
- Generated-header drift risk: manual edits to any shift or mask can silently corrupt register programming. The adjacent `_SHIFT` and `_MASK` pairs must remain consistent with hardware specifications and companion offset headers.
- Reserved-field risk: many registers expose `RESERVED_*` masks. Consumers should avoid writing reserved fields unless generated programming sequences explicitly require preserving or setting them.
- Width/sign risk: masks use `L` suffixes. Call sites must use unsigned or sufficiently wide integer operations when combining masks, especially where masks occupy high bits.
- Hardware-side effect risk: fields such as reset, override enable, power-state, DCC force-write, clock enable, loopback, calibration reset, and request disable can affect live PHY/link behavior if used incorrectly.
- Duplication/aliasing risk: the same hardware concepts repeat across lanes and RX/TX paths with lane-specific prefixes. Automation that strips or rewrites prefixes could accidentally mix lane 0 RX and lane 1 TX fields.

## Unresolved Cross-Chunk References

- Previous chunk: required for the beginning of `C20_PHY_CR2_LANE0_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_2`, including its field shifts and at least the first mask before line 127238.
- Next chunk: required for the remainder of `C20_PHY_CR2_LANE1_DIG_ANA_XF_TX_ANA_CREG05`, specifically the masks after `TX_ANA_BIAS_CURR_MODE_MASK`, and for following lane 1 RX override registers visible immediately after this range.
- Companion file context: register offsets and any register-instance lists are outside this chunk and likely reside in a paired `dcn_3_2_0_offset.h` or related generated ASIC register header.
- Runtime usage context: the exact call paths that program these C20 PHY fields are not visible in this macro-only chunk and must be resolved from DCN 3.2 PHY/link initialization, diagnostics, or generated access-table code.
