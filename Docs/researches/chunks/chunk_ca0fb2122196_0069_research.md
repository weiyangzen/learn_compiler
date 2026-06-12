# Chunk Research: chunk_ca0fb2122196_0069

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 166049-168442

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header slice. It contains only preprocessor constants for 16-bit C20 PHY CR3 lane bit fields: paired `__SHIFT` and `_MASK` macros, plus comment markers naming the register whose fields follow. There are no functions, structs, enums, local variables, executable statements, or runtime branches.

The requested range starts inside `C20_PHY_CR3_LANE2_DIG_ASIC_RX_OVRD_EQ_IN_4`, with only the final `EQ_DFE_TAP5_OVRD_EN_MASK` line visible for that preceding register. It then covers most of the lane 2 RX digital, adaptation, statistics, IQC, analog-transfer, calibration, and analog CREG field definitions. Near the end it crosses into lane 3 TX definitions, covering lane-level/TX ASIC interfaces, TX power-control, TX DCC/statistics/clock-align/LBERT/FIFO fields, and it ends in the middle of `C20_PHY_CR3_LANE3_DIG_ANA_XF_TX_OVRD_OUT_1`.

## APIs and Macro Surface

The API surface is the macro namespace consumed by AMDGPU display/link code and register access helpers. Each field normally has:

- `C20_PHY_CR3_<...>__FIELD__SHIFT`: the bit position used when packing or extracting the field.
- `C20_PHY_CR3_<...>__FIELD_MASK`: the bit mask used to isolate that field in the 16-bit register value.

Major register groups visible in this range are:

- Lane 2 RX ASIC interface and overrides: `ASIC_RX_OVRD_OUT_0`, `ASIC_RX_ASIC_IN_0..3`, `ASIC_RX_CDR_VCO_ASIC_IN`, `ASIC_RX_EQ_ASIC_IN_0..2`, `ASIC_RX_ASIC_OUT_0`, `ASIC_RX_OVRD_MISC`, and additional EQ override inputs `OVRD_EQ_IN_5..11`.
- Lane 2 RX power control: P-state register layouts for `P0`, `P0S`, `P1`, and `P2`, RX power-up timing registers, `RX_CTL`, and `RX_STATUS`.
- Lane 2 RX VCO calibration: VCO calibration controls `CTRL_0..2`, timing `TIME_0..1`, and status `STAT_0..2`.
- Lane 2 RX test and CDR/DPLL controls: RX LBERT control/error counters, CDR controls `CDR_CTL_0..4`, CDR status, DPLL frequency, and upper/lower frequency-bound fields.
- Lane 2 RX adaptation control: adaptation configs `ADPT_CFG_0..12`, reset controls, ATT/VGA/CTLE/DFE tap status registers, DFE VDAC offset fields for data/error/bypass slicers, slicer controls, RX DCC IDAC offset overrides, fast flags, and SSM configuration/final-code fields.
- Lane 2 RX statistics: load values, data masks, match controls, stat controls, sample counters, statistic counters, calibration comparator clock control, stop controls, count shadowing, second sample counter, and extended load-value fields.
- Lane 2 RX IQC and analog-transfer interface: IQC reset/config/status; analog RX control/power overrides; sigdet calibration fields; VCO override outputs; analog calibration mux/range/DAC controls; AFE overrides; scope and slicer controls; IQ sync/bypass/data adjust fields; loopback, AFE update, sample select, termination override, analog status outputs/inputs, and analog CREG00-CREG11/CREG override fields.
- Lane 3 TX entry: lane override/input fields, TX override inputs `ASIC_TX_OVRD_IN_0..5`, TX override output/status fields, lane/TX ASIC input/output fields, TX misc override, TX P-state and power-up timing fields, TX control/status, TX DCC offset and status fields, TX statistic fields, TX clock alignment fields, TX LBERT pattern/control fields, TX level calculation, TX FIFO control, and analog TX override outputs `ANA_XF_TX_OVRD_OUT_0` plus the start of `ANA_XF_TX_OVRD_OUT_1`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is controlled by the surrounding header guard outside this range; all content here is declarative macro data.

The emitted ordering still describes hardware programming structure:

- Lane 2 RX starts at the ASIC-facing override/status interface, then moves through direct ASIC input/output mirrors and equalizer input fields.
- RX power-state and power-up timing fields precede VCO/CDR/DPLL calibration fields, reflecting the likely dependency that RX analog and digital clocks/power must be configured before calibration and tracking.
- Adaptation fields group threshold, mu, saturation, reset, and status controls for ATT, VGA, CTLE, and DFE taps, followed by sampler/search-machine controls and statistic counters used to observe or tune the adaptation process.
- IQC and analog-transfer fields bridge digital controls to analog RX behavior: DCC/IQC offsets, VCO/sigdet/calibration, AFE override, slicer, termination, loopback, and analog CREG debug/override bits.
- The chunk then advances to the next hardware lane, lane 3, and begins with TX-side lane/ASIC overrides before TX power, timing, statistics, link-BERT, FIFO, and analog TX override fields.

Downstream code supplies actual control flow by selecting this DCN 3.2.0 register map and using these macros with register read/modify/write helpers.

## State and Data Semantics

The macros describe hardware-visible state layouts rather than C-owned state. State categories visible in this slice include:

- RX request/handshake state: reset, invert, data enable, request, low-power detect, P-state, rate, width, valid/ack/adaptation status, disable, flyover, CDR tracking, and DFE bypass bits.
- RX equalization and adaptation state: ATT level, VGA gain, CTLE boost/pole/zero, DFE tap values, DFE tap offsets for even/odd data/error/bypass slicers, AFE rate/bias/VCM, IQ, saturation thresholds, adaptation start/reset/done, and SSM final DAC code/status.
- RX power and timing state: per-P-state analog bleeder/AFE/clock/DCC/deserializer/CDR/VCO/DIG/DFE enables, VCO reset/cal/continuous-cal enables, power-up delay fields, fast-start bits, and RX power-state FSM/status fields.
- RX calibration and clock-recovery state: VCO calibration counters/timing/status, DPLL gain and SSC on/off counters, frequency tune values, frequency bounds, PHUG/FRUG status, LBERT mode/sync/error count, DCC/IQC DAC offsets, and comparator/statistic counters.
- RX analog state: analog clock/power/VCO/sigdet/calibration override outputs, mux and DAC control, AFE trim/range/bias controls, scope and slicer controls, IQ sync, loopback, termination code, analog status outputs/inputs, ATB measurement selection, VREG/VCO/IQC reference overrides, and reserved vendor/debug CREG bits.
- Lane 3 TX state: TX reset/invert/data-enable/request/rate/width, TX pre/main/post cursor controls, DCC ranges, RX detect, beacon, boost, loopback, power P-states, power-up timings, TX DCC state, statistics, clock alignment FSM, LBERT patterns, FIFO bypass/read pointer, and analog TX clock/reset/serial/data/refgen/VCM/VREG override fields.

The bit masks are generally 16-bit (`0x0001L` through `0xFFFFL`), with multi-bit fields occupying packed ranges. Many fields use paired value and `*_OVRD_EN` bits; consumers must set both correctly when forcing hardware state instead of observing the ASIC-provided value.

## Dependencies

This header slice depends on the generated AMD display/link register model under `drivers/gpu/drm/amd/include/asic_reg/dcn`. It is intended to be paired with matching DCN 3.2.0 offset definitions and AMDGPU register-access infrastructure.

Visible and implied dependencies include:

- The matching `dcn_3_2_0_offset.h` register offset macros for the same `C20_PHY_CR3_LANE2` and `C20_PHY_CR3_LANE3` register names.
- AMDGPU DC/link code that references these field macros through generated register lists, PHY programming tables, or read/modify/write helper macros.
- Adjacent chunks of this same `dcn_3_2_0_sh_mask.h` file, because this range begins after the start of lane 2 RX EQ override register `OVRD_EQ_IN_4` and ends before the complete lane 3 analog TX override register `ANA_XF_TX_OVRD_OUT_1`.
- Hardware documentation or generated source data for C20 PHY CR3 lane field meanings; this header gives bit positions and masks but not units, legal enumerations, reset values, side effects, or timing requirements.
- Repeated lane conventions: lane 2 RX and lane 3 TX share naming patterns with neighboring lane 0/1/2/3 TX/RX blocks outside this chunk, and consumers often rely on instance-indexed tables that assume those patterns remain stable.

## Risks and Edge Cases

- The chunk starts with only `C20_PHY_CR3_LANE2_DIG_ASIC_RX_OVRD_EQ_IN_4__EQ_DFE_TAP5_OVRD_EN_MASK`; all earlier shift/mask fields for `OVRD_EQ_IN_4` are outside the range. Pair-based analysis must merge with the preceding chunk to avoid treating this as an orphan register.
- The chunk ends at `C20_PHY_CR3_LANE3_DIG_ANA_XF_TX_OVRD_OUT_1__TX_ANA_VREG_FAST_START_MASK`; the remaining masks for `TX_ANA_VREG_FAST_START_OVRD_EN`, bleeder fields, and reserved bit are in the following chunk.
- This is generated hardware ABI. A one-bit mask or shift error can compile cleanly but corrupt PHY programming, calibration, link training, clock recovery, or power sequencing.
- Repeated register shapes create copy/paste risk. `P0`, `P0S`, `P1`, and `P2` are similar but not always perfectly named; for example lane 2 RX PSTATE_P2 includes `RX_P0_ANA_BLEEDER_EN` in the visible macro name, which may be generated naming drift and should not be "fixed" without source-register confirmation.
- Override fields are hazardous: value bits without matching enable bits may be ignored, while enable bits with stale values can force unintended analog/TX/RX behavior.
- Reserved masks are explicit and often cover large portions of the register. Generic write paths must preserve reserved bits unless hardware documentation says otherwise.
- Statistic and status fields reuse `SMPL_CNT*_DONE` style bits across counters; consumers must know whether reads are latched, self-clearing, or require explicit stop/reset, which is not visible in this header.
- Calibration and power sequencing fields imply temporal constraints that are not encoded in the macros. Setting fast/skip bits or force-DAC-write bits out of order can affect PHY bring-up even though the macros themselves are simple constants.

## Unresolved Cross-Chunk References

- Preceding chunk: needed for the full `C20_PHY_CR3_LANE2_DIG_ASIC_RX_OVRD_EQ_IN_4` field list and for the lane 2 RX override context leading into this range.
- Following chunk: needed to complete `C20_PHY_CR3_LANE3_DIG_ANA_XF_TX_OVRD_OUT_1` and continue the lane 3 TX analog-transfer definitions.
- Matching offset chunks: required to map these shift/mask macros to concrete MMIO register offsets and base indices.
- Runtime users are outside this header slice. The merged per-file report should connect these field macros to AMDGPU DC/link PHY initialization, DisplayPort/HDMI lane training, DCC/IQC calibration, CDR/VCO tuning, LBERT diagnostics, and low-power state transitions.
- Neighboring DCN version headers are needed to tell which field layouts are DCN 3.2.0-specific versus shared with adjacent DCN generations.
