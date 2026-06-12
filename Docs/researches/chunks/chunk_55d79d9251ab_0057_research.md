# Chunk Research: chunk_55d79d9251ab_0057

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 136806-139235

## Scope

This chunk is a generated DCN 3.2.0 shift/mask header slice for `C20_PHY_CR2` PHY registers. It is data-only C preprocessor content: no functions, structs, enums, includes, conditionals, or executable statements are introduced in this range.

The visible macros define bit positions and bit masks for 16-bit PHY control/status registers. Naming follows the generated convention:

- `C20_PHY_CR2_<register>__<field>__SHIFT`
- `C20_PHY_CR2_<register>__<field>_MASK`

The range contains 2,133 visible `#define` lines across 298 visible register blocks: 1,064 `__SHIFT` macros and 1,069 `_MASK` macros. The five extra mask macros are caused by the chunk starting in the middle of `C20_PHY_CR2_LANE3_DIG_RX_STAT_CAL_COMP_CLK_CTL`, where the corresponding shift macros are in the previous chunk.

Major visible areas are:

- The tail of `LANE3_DIG_RX_STAT`, including compare-clock control masks, match-pattern controls, sample/stat counters, and load-value extension fields.
- `LANE3_DIG_RX_IQC_CTL`, covering IQ correction reset adjustment, step/jump/bypass configuration, and IQC FSM state.
- `LANE3_DIG_ANA_XF_RX`, a large analog RX transfer/control block for RX analog overrides, power overrides, signal-detect calibration, VCO/CDR configuration, calibration DACs, AFE and slicer settings, IQ/IQC controls, loopback, sample selection, termination-code overrides, analog status, and analog CREG registers.
- `RAWLANE0_DIG_TX`, covering PCS, firmware, IRQ, control, and PMA transfer fields for the raw lane 0 transmit path.
- `RAWLANE0_DIG_RX`, covering PCS, firmware, IRQ, control, and PMA transfer fields for the raw lane 0 receive path.
- `RAWLANE0_DIG_FSM`, covering PHY firmware/FSM override, debug, scratch, lock, fast-path, skip-calibration, and RX calibration status fields.
- The beginning of `RAWLANE1_DIG_TX_PCS_XF`, covering lane override/input and the start of PCS override input fields for raw lane 1.

## APIs And Data Defined

The public API is the set of generated preprocessor constants consumed by AMD display/PHY register-access macros. Each register block has one or more field names, and each field usually has both a shift and mask constant.

Important field groups visible in this chunk include:

- RX statistic and pattern fields: `PTTRN_CR1A_19_5`, `PTTRN_MSK_CR1A_19_5`, `PTTRN_CR1B_19_5`, `PTTRN_MSK_CR1B_19_5`, `PTTRN_CR2A_EN`, `PTTRN_CR2A_4_0`, `STAT_CNT_N_SHD`, `SMPL_CNT2`, `SMPL_CNT*_DONE`, `SC1_STOP`, and `SC1_LD_VAL_EXT_*`.
- IQ correction fields: `BYPASS`, `DATA`, `STEP_SIZE`, `JUMP_DIV1`, `JUMP_DIV2`, `JUMP_DIVN`, `BYPASS_EN`, `DATA_EN`, `USE_DFE_BYPASS`, and `RX_IQC_FSM_STATE`.
- Analog RX override and power fields: `RX_ANA_*_OVRD_EN` pairs for clocks, data rate, DFE taps, DFE enable, bypass slicer, async reset, AFE enable, CDR enable, deserializer enable, bleeder enable, VREG controls, word-clock enable, and miscellaneous analog state.
- Signal-detect, VCO, CDR, calibration, and DAC fields: signal-detect high/low frequency thresholds and calibration enables, VCO load/reference values, CDR PPM max, calibration DAC select/enable, DAC range/controls, RT trim, AFE/slicer/scope controls, loopback, and termination code overrides.
- Analog status and CREG fields: `RX_ANA_STAT*` values, AFE input status, and `RX_ANA_CREG00` through `RX_ANA_CREG11` plus CREG override placeholders.
- TX PCS/PMA/FW fields: reset/request/ack handshakes, P-state/LPD/data enable/invert/clock-ready controls, master MPLL state, DETRX request/result, deskew controls, recalibration force/skip, context select, rate/width/MPLL/DCC/boost/driver fields, firmware lane number, firmware power-up done, RTUNE request/ack, and TX IRQ status/clear/mask/enables.
- RX PCS/PMA/FW fields: reset/request/ack handshakes, P-state/LPD/data enable/invert, CDR SSC, adapt request/in-progress/ack/FOM, margin IQ/VDAC/in-progress/error-clear fields, recalibration bank/loopback, equalization context settings, rate/width/VCO/reference load values, signal-detect thresholds, DCC bypass, VREG clock bypass, continuous/off-canonical adaptation flags, firmware TX pre/main/post direction hints, and RX clock controls.
- RX IRQ and control fields: RX request/rate/P-state/adapt/term-control/margin IRQ mask/enable/status/clear fields, term code, off-canonical and adaptation status, adapt mode/select, PPM drift, CDR detect status, PMA misc control, phase-adjust linear/map/update controls, margin deltas/status/error, IQ read/write code registers, and rate IRQ ack.
- FSM fields: jump address/bank/enable, command start, override enable, memory breakpoints, memory address monitor, status monitor flags, firmware configuration stage, scratch registers 0-11, CR register/memory lock, fast support flags, fast TX/RX startup/power/calibration/adaptation flags, many one-bit skip-calibration controls, and `RST_CAL_DONE`.

Reserved bit fields are explicitly represented with generated names such as `RESERVED_15_1`, `RESERVED_15_4`, or `RESERVED_15_15`. These are part of the generated macro API because callers may use full-register masks or generated field tables, but consumers should not treat reserved fields as stable programmable hardware features.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through code that reads, writes, or updates PHY registers.

A typical consumer flow is:

1. A DCN 3.2.0 PHY/display source includes this shift/mask header together with the matching offset header.
2. Register helper macros paste register and field names into `C20_PHY_CR2_*__SHIFT` and `C20_PHY_CR2_*_MASK` constants.
3. MMIO or PHY indirect-access helpers use the offset macro for the register and these masks/shifts to isolate or update a field.
4. The resulting writes influence PHY state machines, TX/RX handshakes, analog calibration, IRQ routing, adaptation, margining, and firmware/FSM debug flows.

Within the represented hardware, the visible fields describe several protocol-like flows: reset/request/ack transfers between PCS/PMA/FW blocks, IRQ mask/status/clear sequences, RX adaptation and margining sequences, TX/RX rate-change acknowledgements, firmware power-up/configuration completion, and FSM jump/override/debug operations. The header does not implement those flows; it only names the bit layout used by the executable driver code.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data.

State affected by consumers includes:

- Lane 3 RX statistic counters, pattern matchers, sampling windows, and IQ correction controls.
- Lane 3 analog RX state: clocks, data rate, DFE/slicer/bypass enables, resets, AFE/CDR/deserializer power, VREG/word-clock controls, signal-detect calibration, VCO/CDR programming, calibration DACs, AFE and slicer settings, loopback, term codes, and analog CREG state.
- Raw lane 0 TX state: PCS/PMA/FW request/ack sequencing, loopback controls, lane/link number, P-state and low-power controls, data enable, inversion, MPLL selection, deskew, recalibration, context configuration, IRQ delivery, termination, clocking, RTUNE, and firmware power-up completion.
- Raw lane 0 RX state: PCS/PMA/FW sequencing, equalization and DFE settings, CDR/VCO controls, adaptation and margining control/status, RX clocking, IRQ delivery, termination, IQ/phase adjustment, and PMA misc controls.
- Raw lane 0 FSM state: command override, firmware stage, scratch words, lock bits, debug breakpoints/status monitors, fast-path controls, skip-calibration controls, and reset-calibration completion.
- Raw lane 1 TX PCS state begins at the end of the chunk, but only its initial lane and override input fields are visible here.

Because almost all visible registers are 16-bit layouts, most masks occupy subsets of `0x0001L` through `0xFFFFL`. Multi-bit fields must be shifted and masked consistently; single-bit fields commonly pair a shift with a one-bit mask.

## Dependencies

- This header depends conceptually on the matching DCN 3.2.0 register offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, for register addresses. This chunk only supplies field layout.
- It is part of the generated AMDGPU DCN register contract. Consumers in AMD display and PHY code depend on exact token names for macro-pasting register tables and field update helpers.
- The `C20_PHY_CR2` prefix ties these fields to a specific PHY/register block. Other generated headers for nearby ASICs or PHY instances may have similarly named fields but are not interchangeable without verifying offsets and field layouts.
- Hardware meaning is external to this header. The authoritative semantics for fields such as `ADAPT_REQ`, `MARGIN_IQ`, `DCC_BYPASS`, `MPLLA_STATE`, `FSM_JMP_ADDR`, or `SKIP_RX_*_CAL` come from PHY firmware/hardware specifications and from the driver code that sequences those fields.
- Boundary dependencies are present: the first visible lines complete a register block that started before line 136806, and the lane 1 TX PCS family continues after line 139235.

## Risks And Invariants

- Exact bit layout is the main invariant. A wrong shift or mask can silently program the wrong PHY bit, which may break link training, clocking, analog calibration, DFE/equalization, IRQ delivery, power state transitions, or firmware/FSM control.
- The generated naming convention is itself an API. Renaming fields, changing suffixes, or altering instance prefixes can break token-pasting consumers even if numeric values are unchanged.
- Many fields are paired override-value/override-enable bits. Setting a value bit without the corresponding `*_OVRD_EN`, or enabling an override with a stale value, can force unintended PHY state.
- Reset/request/ack fields encode handshakes across PCS, PMA, and firmware-facing blocks. Incorrect masks can cause polling loops to wait on the wrong bit or acknowledge the wrong event.
- IRQ status and IRQ clear fields are separate registers. Confusing `*_IRQ`, `*_IRQ_CLR`, `IRQ_MASK`, and `IRQ_EN_FLAGS` fields can either lose interrupts or leave level/status bits uncleared.
- Calibration skip and fast-path fields are hazardous because they bypass normal PHY setup phases. Even though they are one-bit fields with simple masks, their runtime use likely depends on ASIC stepping, firmware stage, lane state, and board conditions.
- Reserved masks are generated and visible, but they should not be treated as permission to write arbitrary reserved bits. Register update helpers should preserve reserved fields unless hardware documentation explicitly says otherwise.
- This range is not a complete semantic unit. Line 136806 starts with only mask macros for `LANE3_DIG_RX_STAT_CAL_COMP_CLK_CTL`; any local validation that expects each visible mask to have a visible shift must account for previous-chunk continuation.
- Lane instance boundaries matter. This chunk moves from `LANE3` analog/stat controls to `RAWLANE0` TX/RX/FSM controls and then to `RAWLANE1` TX PCS controls. Copying a field prefix across lane families can compile while targeting a different physical lane/register block.

## Unresolved Cross-Chunk References

- The shift macros and register comment for `C20_PHY_CR2_LANE3_DIG_RX_STAT_CAL_COMP_CLK_CTL` are before line 136806. This chunk only shows its final masks: `PRECHRGE_CNT`, `REF_DIV_CNT`, `DIV1_CLK_SEL`, `COMP_CLK_EN`, and `RESERVED_15_8`.
- The raw lane 1 TX PCS block continues after line 139235. This chunk ends after `C20_PHY_CR2_RAWLANE1_DIG_TX_PCS_XF_OVRD_IN_0`; later lane 1 TX PCS, firmware, IRQ, PMA, RX, and FSM fields are outside the requested range.
- The offset definitions needed to bind these field layouts to register addresses are outside this file and this chunk.
- The executable code that sequences PHY resets, calibrations, adaptations, margining, IRQ handling, and FSM override/debug operations is outside this generated header.
- The hardware/firmware specification that defines valid values, side effects, timing requirements, and reserved-bit policy for these fields is not present in the chunk.
