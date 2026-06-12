# Chunk Research: chunk_1389c21f9906_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 98001-100382

## Scope

This chunk is a generated DCN 3.2.0 shift/mask header slice for C20 PHY CR1 lane register fields. It contains only C preprocessor definitions and register-name comments; there are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the lane 1 RX analog `C20_PHY_CR1_LANE1_DIG_ANA_XF_RX_ANA_IQC_DATA_ADJUST_CLK` field group, continues through the tail of lane 1 RX analog field definitions, then switches to a broad lane 2 PHY field map. The lane 2 coverage includes ASIC TX/RX override and ASIC input/output fields, TX power/control/status, TX DCC/stat/clock-align/LBERT/FIFO fields, TX analog-interface fields, RX ASIC override/input/output fields, RX power/control/status, RX VCO calibration, RX LBERT/CDR/DPLL fields, and the start of RX adaptation-control fields.

Within the requested line range there are 2,176 `#define` lines: 1,088 `__SHIFT` macros and 1,088 `_MASK` macros, grouped under 207 visible register-comment blocks. The apparent balance of shift/mask counts hides two cross-boundary partial groups: the first two lines are masks for a group whose shifts are in the previous chunk, while the last visible group has only shifts in this chunk and its masks begin at line 100383.

## APIs And Data Defined

- The public surface is a generated set of field macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Each register-comment block, for example `//C20_PHY_CR1_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, is followed by paired shift and mask constants for its fields.
- Numeric values are mostly 16-bit field positions and masks with `L` suffixes, matching PHY register width conventions in this part of the generated database.
- The lane 1 tail covers RX analog calibration, loopback, sampler selection, termination override/status, AFE override, analog control registers `CREG00` through `CREG11`, and `CREG0/CREG1_OVRD`.
- The lane 2 TX-side groups include ASIC lane/TX override controls, TX power states `P0`, `P0S`, `P1`, `P2`, TX power-up timing, TX DCC IDAC offsets/status, stat counters, clock align, LBERT pattern/control, FIFO, and TX analog override/status/control registers.
- The lane 2 RX-side groups include ASIC RX override controls for DFE/VGA/CTLE/CDR/VCO/signal-detect paths, RX power states and timing, VCO calibration controls/status, CDR controls/status, DPLL frequency bounds, and adaptation controls for CTLE/VGA/ATT/DFE thresholds, reset/status, slicer levels, DCC offsets, and fast-settle flags.

These macros are an API for token-pasting register helpers. Consumers do not call code from this file; they include it so that register access macros can paste a register and field name into the matching `__SHIFT` and `_MASK` constants.

## Control Flow

There is no runtime control flow in this chunk. Its effect is compile-time substitution into code that reads, writes, or updates C20 PHY fields.

The typical consuming flow is:

1. DCN 3.2 code includes `dcn_3_2_0_offset.h` and this matching `dcn_3_2_0_sh_mask.h`.
2. Register helper macros select an indexed or MMIO register address from offset definitions and select field layout from these shift/mask macros.
3. Read-modify-write helpers clear a field with `_MASK`, shift a new value by `__SHIFT`, and write the resulting register value.
4. Read helpers mask and shift hardware values back into logical field values.

This chunk therefore influences runtime behavior indirectly: an incorrect bit position or mask can make later PHY configuration code program the wrong lane 2 TX/RX bit or misread PHY training and calibration status.

## State And Data Effects

- The header has no mutable software state.
- The constants describe mutable hardware state in the C20 PHY CR1 lane registers.
- TX state represented here includes lane overrides, power states, transmit data/clock enable controls, DCC calibration and offsets, equalization/status, analog control registers, LBERT test pattern setup, FIFO status/control, and clock-alignment status.
- RX state represented here includes ASIC override paths, signal-detect and VCO controls, equalization/adaptation controls, power states, VCO calibration, CDR/DPLL controls, DFE tap status, slicer levels, DCC offsets, and fast-settle status flags.
- Several fields follow paired value/override-enable conventions, such as `*_OVRD_VAL` plus `*_OVRD_EN`, or `VAL` plus `OVRD_EN`. Consumers must usually set both fields coherently for an override to take effect.
- Status fields such as `ASM1_DONE`, `ASM1_STATE`, `DAC_CTRL_STATE`, `DFE_TAP*_ADPT_CODE`, `RX_VCO_*`, and CDR/DPLL status are readback data; control fields such as reset, start, pstate, enable, threshold, and IDAC offset fields are programmed by software or firmware paths.

## Dependencies

- This file is included by DCN 3.2 components such as `dmub/src/dmub_dcn32.c`, `dc/irq/dcn32/irq_service_dcn32.c`, `dc/gpio/dcn32/hw_translate_dcn32.c`, `dc/gpio/dcn32/hw_factory_dcn32.c`, `dc/resource/dcn32/dcn32_resource.c`, and `dc/clk_mgr/dcn32/dcn32_clk_mgr.c`.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`. It supplies address or indexed-register selectors for DCN 3.2 register access, while this file supplies field layout.
- These constants depend on AMD display register-helper conventions that derive field masks and shifts by token pasting. Exact spelling of register names, field names, `__SHIFT`, and `_MASK` suffixes is part of the interface.
- The C20 PHY register database appears in related generated headers under other IP namespaces such as `asic_reg/dpcs`; the same lane/adaptation field shapes are repeated across PHY instances and ASIC variants.
- Absolute hardware behavior depends on firmware and low-level PHY access paths outside this chunk. This slice only defines bit positions, not the sequences that safely program them.

## Risks And Invariants

- The main invariant is generated-register fidelity. A one-bit shift or mask error can silently program the wrong PHY bit, which is especially risky for power state, calibration, termination, DCC, CDR, DPLL, and adaptation controls.
- Macro names must remain exact. Register-helper token pasting will fail to compile or select the wrong field if a lane number, register component, or field suffix is changed.
- The lane number is semantically significant. Much of this chunk is `LANE2`; copying values or names across lane 0/1/2/3 blocks without preserving the lane prefix can route code to the wrong physical lane.
- Paired `__SHIFT` and `_MASK` definitions are expected for each field, but chunk-local validation must account for boundary splits at lines 98001-98002 and 100381-100382.
- Override fields are high risk because setting an override value without the matching override-enable, or vice versa, may compile and run but leave hardware in an unexpected mode.
- Reserved masks are explicitly defined and often cover large parts of the 16-bit register. Consumers should not treat reserved fields as safe programmable state unless another authoritative source requires it.
- Many status and calibration fields encode multi-bit state machines or analog codes. The header names document only bit layout, not valid value ranges, timing, polling requirements, or side effects.

## Unresolved Cross-Chunk References

- Lines before 98001 contain the shifts and first mask for `C20_PHY_CR1_LANE1_DIG_ANA_XF_RX_ANA_IQC_DATA_ADJUST_CLK`; this chunk starts with the remaining masks for that group.
- Lines after 100382 contain the masks for `C20_PHY_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_12` and continue into `SSM_SSM_CFG_*` and later lane 2 adaptation-control groups.
- Earlier chunks define the preceding lane 1 C20 PHY CR1 RX analog controls and likely the corresponding lane 0/lane 1 TX/RX blocks used for pattern comparison.
- Later chunks are needed to see the rest of lane 2 RX adaptation state, any lane 3 definitions, and the file's eventual close.
- The code that actually sequences C20 PHY CR1 programming is outside this generated header, so valid ordering, delays, polling loops, and firmware ownership rules cannot be determined from this chunk alone.
