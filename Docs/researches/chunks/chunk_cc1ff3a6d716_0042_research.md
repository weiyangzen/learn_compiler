# Chunk Research: chunk_cc1ff3a6d716_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 100383-102765

## Scope

This chunk is a generated AMD DCN 3.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, includes, conditionals, or executable statements. Every non-comment definition in this range is a bit-field encoding macro, either `__SHIFT` or `_MASK`, for C20 PHY CR1 lane register fields.

The range starts mid-register in `C20_PHY_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_12`: the field shift macros for `DFE1_MAX_SAT` and `RESERVED_15_7` are immediately before this chunk, while the corresponding masks are at lines 100383-100384. It then covers lane 2 RX adaptation SSM, RX statistics, IQC, and analog RX interface masks. At line 101332 it transitions to lane 3, covering lane-level ASIC override/input fields, TX override/status/power/calibration/stat/LBERT/FIFO/analog TX fields, then lane 3 RX ASIC override/input/output/equalizer fields and RX power-state masks. The range ends mid-register in `C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P1`; additional masks for that register continue after line 102765.

## APIs And Exports

The exported surface is a macro API for AMDGPU/DC register access code and generated register tables:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted bit mask for extracting or updating the field.
- `//<REGISTER>` comments group the following shift/mask macros but are not compiled symbols.

Major macro groups in this range:

- Lane 2 RX adaptation control: `ADPT_CFG_12` mask tail, SSM configuration registers `SSM_CFG_0` through `SSM_CFG_4`, and `SSM_FINAL_CODE`.
- Lane 2 RX statistics: load values, data masks, pattern match controls, statistic/correlation controls, sample counters, statistic counters, comparator clock control, stop/status selectors, shadow count, and extended load values.
- Lane 2 RX IQC and analog interface: IQC reset/config/status, RX control and power override outputs, signal-detect calibration, VCO override output, RX calibration, VDAC/DAC control, AFE override input, scope/slicer/IQ/IQC controls, loopback, AFE update, DFE/bypass/phase sample selects, termination-code overrides, status in/out, and analog CREG00-CREG11 plus CREG override placeholders.
- Lane 3 ASIC lane/TX interface: lane loopback and transceiver mode overrides; TX override inputs/outputs; TX ASIC input/output status; TX P-state controls for P0/P0S/P1/P2; TX power-up timing, control/status, DCC offset/stat, statistic/load/counter/control registers, clock alignment, LBERT pattern/control, level calculation status, and FIFO control.
- Lane 3 analog TX interface: TX override outputs, termination-code overrides, analog DCC control/calibration fields, EQ override/status fields, TX status in/out, and analog CREG00-CREG05 plus CREG override placeholders.
- Lane 3 ASIC RX interface: RX override inputs, signal-detect/VCO/EQ overrides, override output, RX ASIC input/output/status, CDR/VCO and EQ ASIC input fields, RX override misc fields, extended EQ override inputs 5-11, and RX P-state controls for P0/P0S plus the visible prefix of P1.

There are 2,180 `#define` entries in the requested range, all matching the shift/mask pattern.

## Control Flow

There is no local control flow. The chunk is declarative data encoded as preprocessor macros. Runtime behavior is supplied elsewhere when display or PHY code includes this header and passes these constants to register helper macros for masked MMIO read, write, update, or poll operations.

The generated ordering is consistent:

1. A register comment introduces the register name.
2. All `__SHIFT` field constants for that register normally appear first.
3. Matching `_MASK` constants follow in the same field order.
4. Repeated hardware instances duplicate field layouts with lane-specific prefixes such as `LANE2` and `LANE3`.

The chunk boundaries break that pattern twice: the opening `ADPT_CFG_12` register has only mask macros in range, and the closing `RX_PSTATE_P1` register has shifts and only the first three post-`VCO` masks in range.

## State Model

The constants describe hardware-visible MMIO bit fields, not software-owned state. The visible state falls into several groups:

- Lane 2 RX adaptation and measurement state: SSM setup/start/final-code fields, adaptation saturation mask tail, statistic match patterns, sample/count accumulators, correlation/stat source selectors, counter enables, pause/clock controls, valid-loss clearing, and statistic stop/shadow controls.
- Lane 2 RX analog control state: power/clock/reset overrides, signal-detect calibration, VCO calibration/reset/continuous-calibration controls, RX DAC/VDAC settings, AFE/VGA/CTLE/bias override controls, sampler selection, loopback, termination codes, status readback, and analog CREG configuration bits for ATB, VREG, loopback, signal detect, termination, VCO/IQC references, and scope ranges.
- Lane 3 TX state: lane loopback and transceiver mode, TX resets and data enable, request/response and P-state surfaces, P0/P0S/P1/P2 power bits, power-up timing fields, DCC calibration offsets, statistics, clock alignment status, LBERT patterns, FIFO state, TX EQ controls, analog DCC and CREG controls, and TX status readback.
- Lane 3 RX state: RX reset/invert/data-enable/request/LPD/P-state overrides, signal-detect and VCO overrides, equalizer/DFE/AFE override inputs, ASIC input and output handshakes, RX CDR/VCO/equalizer reported values, and RX P0/P0S/P1 power-state bits.

Many fields are paired control/value and override-enable bits (`*_OVRD_EN`, `*_OVRD_VAL`, `*_OVRD_*`). Several status/readback groups expose done, valid, ack, busy, calibration, counter, or final-code state, but this header does not encode read/write permissions or side effects.

## Dependencies

This chunk depends on external generated and handwritten AMD display infrastructure:

- Companion DCN 3.2 address/offset headers define the actual MMIO register addresses. This `sh_mask` header only defines field positions and masks.
- AMDGPU/DC register helpers combine these macros with register addresses for read-modify-write access.
- Generated register-field tables likely refer to these names through field-table macros such as `SF(...)` or related DC helpers, but this chunk does not contain those tables.
- Hardware documentation or generated enum/value definitions are required to interpret multi-bit values such as `SSM_DAC_SEL`, `SSM_DEST_SEL`, `FSM_STATE`, statistic/correlation source selectors, analog data rates, P-state encodings, LBERT modes, EQ/DFE tap settings, VCO controls, and CREG configuration values.
- Correct semantics also depend on the PHY lane-instance mapping outside this slice: lane 2 RX fields precede the lane 3 block, while lane 3 continues beyond this chunk.

## Risks And Fragility

- Boundary incompleteness: line 100383 starts with only the `_MASK` half of `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_12`; its `__SHIFT` macros are outside the range. Line 102765 stops before the remaining `LANE3_DIG_RX_PWRCTL_RX_PSTATE_P1` masks.
- Mask/shift pairing is purely name-based. Any consumer or generator that loses the exact register/field prefix can silently pair the wrong shift with a same-looking mask from another lane or P-state.
- The file is highly repetitive across lanes and power states. `LANE3` P-state blocks use similar fields with only `P0`, `P0S`, `P1`, or `P2` token differences; copy or script errors can be hard to detect by visual inspection.
- Generated field naming includes apparent quirks that consumers must preserve exactly, for example `NUN_BIN_STEPS` in `SSM_CFG_1` and `RX_P0_ANA_BLEEDER_EN` inside the later `RX_PSTATE_P2` block just after this range. Normalizing names can break references.
- Reserved-field masks are exported like functional fields. Register update code should preserve reserved bits unless hardware documentation explicitly allows writing them.
- Several fields represent self-clearing operations, calibration triggers, resets, or status bits (`START_SSM`, `*_CLR`, `*_DONE`, `*_RST`, `*_CAL_*`, `UPDATE_SELF_CLEAR_DISABLE`). The macro names do not document timing, polling requirements, or write-one side effects.
- Hex constants use `L` suffixes. Consumers should treat them as unsigned register masks, especially for upper-bit masks such as `0x8000L`, `0xC000L`, `0xE000L`, and `0xFFFFL`.

## Unresolved Cross-Chunk References

- Previous chunk: `C20_PHY_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_12__DFE1_MAX_SAT__SHIFT` and `...RESERVED_15_7__SHIFT` at lines 100381-100382 complete the opening register.
- Previous chunk: earlier lane 2 RX adaptation control registers before `ADPT_CFG_12` are outside this range.
- Next chunk: `C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P1__RX_P1_DIG_CLK_EN_MASK`, `...ANA_DFE_EN_MASK`, `...ANA_BYPASS_SLC_EN_MASK`, and `...RESERVED_15_14_MASK` continue after line 102765.
- Next chunk: `C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P2` begins after the completed P1 register and is not part of this requested range.
- External context: actual register offsets, reset values, access permissions, side effects, enum meanings, and which driver paths program these C20 PHY CR1 lane fields are not visible in this chunk.
