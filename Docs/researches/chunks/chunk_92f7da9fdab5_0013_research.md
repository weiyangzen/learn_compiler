# Chunk Research: chunk_92f7da9fdab5_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 28648-31014

## Scope

This chunk is a generated AMD DPCS 4.2.2 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for hardware register fields. There are no functions, types, runtime branches, loops, locks, allocations, or direct MMIO accesses in this range.

The range starts mid-register in `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1`, containing only the final mask definitions for that register, then covers the tail of CR1 lane1 digital RX-stat, MPHY, analog TX/RX, signal-detect, DCC, and analog lane control/status definitions. It then begins CR1 lane2 and covers lane2 digital ASIC override/ASIC input-output fields, TX/RX power-control, TX clock/LBERT, RX VCO calibration, CDR/DPLL/adaptation/statistics fields, MPHY fields, and early analog TX override fields. The range ends mid-register in `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT`, after the first five shift definitions and before the remaining shifts and masks.

## Exported APIs and Macro Families

- `DPCSSYS_CR1_LANE1_DIG_RX_STAT_*` tail macros describe lane1 RX-stat sample counters, seven statistic counters, pattern match controls, statistic control bits, clocking, sampling delay, valid-loss clearing, and statistic stop control. The first visible lines are only masks for the already-started `STAT_CTL1` register.
- `DPCSSYS_CR1_LANE1_DIG_MPHY_RX_*` macros expose lane1 MPHY low-speed RX controls: PWM polarity/data polarity, low-speed termination count, and analog PWM clock-stable count.
- `DPCSSYS_CR1_LANE1_DIG_ANA_TX_*` and `DPCSSYS_CR1_LANE1_ANA_TX_*` macros cover lane1 TX analog override and native analog controls. Visible fields include clock/data/refgen/reset/serial enables, data-rate and div4 controls, RX-detect enable, termination code/source overrides, EQ leg pull enables/directions, pre/post EQ controls, DCC DAC controls, TX power override, ATB measurement controls, misc/reserved registers, and override clocks.
- `DPCSSYS_CR1_LANE1_DIG_ANA_RX_*` and `DPCSSYS_CR1_LANE1_ANA_RX_*` macros cover lane1 RX analog override and native analog controls. Visible fields include RX data-rate, word clock, div4, DFE taps, adaptation enable, loopback clock, override enable, power/VCO/calibration overrides, DAC control selection, AFE ATT/VGA and CTLE values, scope and slicer controls, IQ phase/sense controls, term-code controls, CDR/deserializer, RX power, squelch, calibration, ATB reference/measurement/force controls, and reserved state.
- `DPCSSYS_CR1_LANE1_DIG_ANA_STATUS_*`, `DPCSSYS_CR1_LANE1_DIG_ANA_MPHY_OVRD_OUT`, and `DPCSSYS_CR1_LANE1_DIG_ANA_SIGDET_*` expose lane1 analog readback/override surfaces for TX/RX status, MPHY signaling, signal detect thresholds, detection state, power, calibration, and DCC DAC override.
- `DPCSSYS_CR1_LANE2_DIG_ASIC_*` macros begin the lane2 digital interface. They define lane-level, TX, RX, EQ, CDR/VCO, override input, ASIC input, and ASIC output field layouts, including valid/done/status bits, power/data-rate/clock/reset controls, termination/EQ/DFE-related fields, and OCLA visibility.
- `DPCSSYS_CR1_LANE2_DIG_TX_PWRCTL_*` and `DPCSSYS_CR1_LANE2_DIG_RX_PWRCTL_*` macros define lane2 TX/RX power-state programming fields for P0/P0S/P1/P2, power-up timing fields, and DCC DAC CR-bank address/data/control/range/select/ack/address fields.
- `DPCSSYS_CR1_LANE2_DIG_RX_VCOCAL_*`, `DPCSSYS_CR1_LANE2_DIG_RX_CDR_*`, and `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_*` macros cover lane2 RX VCO calibration controls/timers/status, CDR control/status, and DPLL frequency/bound fields.
- `DPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_*` macros expose lane2 RX adaptation configuration and readback state: adaptation config registers 0-9, reset-adaptation config, ATT/VGA/CTLE/DFE tap status, even/odd data and error VDAC offsets, slicer levels, adaptation reset, DAC control selections, and adaptation CR-bank address/data.
- `DPCSSYS_CR1_LANE2_DIG_RX_STAT_*` macros expose lane2 RX-stat load/data masks, pattern match controls, statistic controls, sample/stat counters, calibration comparator clock control, and stop control.
- `DPCSSYS_CR1_LANE2_DIG_MPHY_RX_*` and `DPCSSYS_CR1_LANE2_DIG_ANA_TX_*` macros repeat the lane1 MPHY/analog TX override structure for lane2 through `DIG_ANA_TX_EQ_OVRD_OUT_5`. The last visible register, `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT`, is incomplete in this chunk.

## Control Flow and Programming Model

This header has no executable control flow. The implied programming model is register composition by consumers elsewhere: select a companion MMIO register offset, shift a field value by the `__SHIFT` macro, mask it with the corresponding `_MASK`, and preserve or update neighboring bits according to hardware semantics.

Several hardware flows are visible from field naming:

- RX-stat flows configure pattern match masks and statistic controls, optionally gate statistic clocks or sampling, then read sample/stat counters and completion bits.
- Override flows use `*_OVRD_IN`, `*_OVRD_OUT`, and explicit `*_OVRD_EN` fields to force analog or ASIC-facing lane state instead of normal hardware-controlled values.
- Power-state flows program P0/P0S/P1/P2 control fields and timing counters for TX/RX bring-up, then rely on adjacent status/ack fields in related blocks.
- Calibration and adaptation flows configure VCO calibration, CDR/DPLL bounds, adaptation settings, DAC selections, and reset controls, then observe status and tap/offset readback fields.
- DCC/CR-bank flows expose address/data/control/ack style registers, implying sequenced register-bank access outside this header.

## State Represented

The macros represent hardware bit layouts rather than software-owned state. Visible state categories include:

- Lane1 RX-stat counter state, sample completion, pattern matching, valid loss, statistic enable/stop, and sampling delay controls.
- Lane1 TX analog state for clocking, reset, serialization, data rate, termination, driver source, equalization leg pull settings, DCC DAC, power override, ATB measurement, and miscellaneous analog controls.
- Lane1 RX analog state for power, VCO, calibration, AFE/CTLE/slicer/scope behavior, IQ adjustment, term codes, squelch, CDR/deserializer, ATB measurement, and status readback.
- Lane2 digital ASIC boundary state for lane/TX/RX override inputs, ASIC inputs, ASIC outputs, EQ inputs, CDR/VCO status, OCLA visibility, and normal-vs-override signal paths.
- Lane2 TX/RX power-management state, including per-power-state controls and power-up timing.
- Lane2 RX calibration/adaptation state, including VCO calibration status, CDR/DPLL values, adaptation configuration, ATT/VGA/CTLE/DFE tap readbacks, DAC offsets, slicer levels, and CR-bank access.
- Lane2 RX statistic and MPHY state, followed by partial lane2 analog TX/RX override state at the end of the chunk.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the generated AMD ASIC register-header naming convention. It is intended to be paired with the matching DPCS 4.2.2 register offset/base-index headers that define the actual MMIO addresses for the `DPCSSYS_CR1_LANE*` registers.

Consumers are AMDGPU DRM/DC/DPCS register-access code and generated register helper macros that combine offsets, masks, and shifts to read, write, poll, or compose fields. This chunk does not define enum meanings for multi-bit fields, reset values, legal value ranges, units for timing/count fields, write-one-to-clear behavior, or sequencing constraints for power, reset, calibration, adaptation, and override operations.

## Risks

- The chunk starts mid-register at line 28648. The shifts and first masks for `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1` are outside this range, so this chunk alone cannot fully describe that register.
- The chunk ends mid-register at line 31014. `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT` continues after the requested range with additional shifts and masks, so any generated consumer documentation from this chunk alone would be incomplete for that register.
- Many definitions target analog, power, calibration, CDR/DPLL, adaptation, and override controls. Wrong field values or missing preserve-mask behavior in consumers could alter adjacent bits and destabilize physical-link bring-up or training.
- Repeated lane1/lane2 structures invite copy/paste assumptions. Similar field names do not prove identical valid values, timing requirements, or side effects across lanes.
- Status, ack, reset, stop, clear, override-enable, and reserved fields are adjacent throughout the slice. Driver code must know which fields are read-only, write-one-to-clear, self-clearing, or reserved from hardware documentation outside this header.
- Multi-bit masks expose widths but not encodings. Data-rate, EQ, DAC, DFE tap, VCO, CDR, DPLL, power-state, and CR-bank fields need companion specifications or driver code to interpret safely.

## Unresolved Cross-Chunk References

- Lines before 28648 contain the beginning of `DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1`, including the register marker, all shift definitions, and earlier masks.
- Earlier chunks likely cover the beginning of CR1 lane1 and are needed to compare the full lane1 digital ASIC, TX/RX power, VCO calibration, CDR/DPLL, and adaptation layout against the lane2 layout visible here.
- Lines after 31014 continue `DPCSSYS_CR1_LANE2_DIG_ANA_RX_CTL_OVRD_OUT` with the remaining shifts and all masks, then likely continue the lane2 analog RX/TX register families mirroring the lane1 tail in this chunk.
- Companion `dpcs_4_2_2_offset.h` or related generated address headers are required to bind these field macros to actual register addresses.
- Driver source outside this header is required to resolve semantic questions about enum values, calibration/adaptation ordering, CR-bank transaction sequencing, power/reset timing, and status/ack/clear behavior.
