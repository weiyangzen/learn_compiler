# Chunk Research: chunk_f6e29fd82153_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 50070-52438

## Scope

This chunk is a generated-style C preprocessor register field map for AMD DPCS 4.2.2 hardware. It contains only `#define` constants for field shifts and masks; it declares no functions, structs, enums, storage, or executable statements. The API surface is the macro namespace used by AMDGPU display/link code and register helper macros to pack, clear, and extract MMIO bitfields.

The requested range starts mid-register at `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`: only the mask macros are visible here, while the corresponding shift macros are immediately before the chunk. The range also ends mid-register at `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1`: several trailing mask macros for TX PWM clock enable and reserved bits are immediately after this chunk.

## APIs And Register Families

- Lane 2 digital RX fields:
  - `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL` and `LBERT_ERR` expose lane BERT mode/sync and error count/overflow fields.
  - `DPCSSYS_CR2_LANE2_DIG_RX_CDR_CDR_CTL_[0-4]`, `CDR_STAT`, `DPLL_FREQ`, and `DPLL_FREQ_BOUND_[0-1]` define clock-data-recovery, spread-spectrum count/gain, DPLL frequency, and frequency bound fields.
  - `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_*` defines adaptation controller configuration, thresholds, mu values, reset, attenuator/VGA/CTLE/DFE tap status, slicer offsets, DAC control selection, and CR bank address/data fields.
  - `DPCSSYS_CR2_LANE2_DIG_RX_STAT_*` defines status matching, sampling, counter, comparator clock, stop, and mask/control fields.
  - `DPCSSYS_CR2_LANE2_DIG_MPHY_RX_*` defines MPHY RX PWM, termination, and analog PWM clock stable count fields.
- Lane 2 digital-to-analog override/status fields:
  - `DPCSSYS_CR2_LANE2_DIG_ANA_TX_*` provides TX analog override outputs for power, termination code, EQ, DCC DAC, clock, and miscellaneous TX control.
  - `DPCSSYS_CR2_LANE2_DIG_ANA_RX_*` provides RX analog override/control fields for power, VCO, calibration, DAC control, AFE attenuator/VGA/CTLE, scope, slicer, IQ phase/sense, signal-change enables, phase-adjust clock, status, termination code, MPHY, and signal-detect overrides.
- Lane 2 analog TX/RX fields:
  - `DPCSSYS_CR2_LANE2_ANA_TX_*` defines measurement override, power override, alternate bus, ATB routing, DCC DAC/control, termination code/control, override clock, miscellaneous TX controls, and reserved analog TX bytes.
  - `DPCSSYS_CR2_LANE2_ANA_RX_*` defines RX clock, CDR/deserializer, slicer control, power control, signal quality, calibration, ATB/reference/measurement/force, and reserved analog RX fields.
- Lane 3 digital ASIC/TX/RX fields:
  - `DPCSSYS_CR2_LANE3_DIG_ASIC_*` defines lane, TX, and RX override inputs/outputs plus ASIC input/output state fields.
  - `DPCSSYS_CR2_LANE3_DIG_TX_PWRCTL_*` defines TX power-state registers for P0/P0S/P1/P2, power-up timing registers, DCC CR bank access, DAC control/range/selection/ack/address, and clock alignment.
  - `DPCSSYS_CR2_LANE3_DIG_TX_LBERT_CTL` exposes lane 3 TX BERT control fields.
  - `DPCSSYS_CR2_LANE3_DIG_RX_STAT_*` repeats RX status matching, sampling, counter, comparator clock, and stop fields for lane 3.
- Lane 3 digital/analog TX fields:
  - `DPCSSYS_CR2_LANE3_DIG_ANA_TX_*` provides TX analog override/status fields analogous to lane 2, but the visible lane 3 digital analog section is TX-focused and does not include the lane 2 RX override families in this chunk.
  - `DPCSSYS_CR2_LANE3_ANA_TX_*` defines lane 3 analog TX measurement, power, alternate bus, ATB, DCC, termination, clock, miscellaneous, and reserved fields.
- Common raw digital fields:
  - `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL` defines common PHY function reset.
  - `DPCSSYS_CR2_RAWCMN_DIG_MPLLA_*` and `MPLLB_*` define MPLL A/B override controls for word div2, TX clock divider, div10/div8 clocks, bandwidth, SSC range/clock/enables, and fractional-N override values.
  - `DPCSSYS_CR2_RAWCMN_DIG_LANE_FSM_OP_XTND` defines a single lane FSM extension data bit.
  - `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1` defines common override pairs for MPLL init-cal disable, RTUNE request, HDMI mode enable, and TX PWM clock selection. The final TX PWM enable masks are outside this range.

The chunk contains 2,138 `#define` entries: 1,069 `__SHIFT` constants and 1,069 `_MASK` constants across 232 visible register comment groups.

## Control Flow

There is no runtime control flow in this chunk. The only operational model is compile-time macro substitution. Driver code includes this header, selects a `REGISTER__FIELD_MASK` and matching `REGISTER__FIELD__SHIFT`, and uses those constants with lower-level register read/modify/write helpers. The file ordering is register-table ordering by lane and block, not algorithmic ordering.

## State Model

The chunk does not own software state. It names bit ranges for external hardware state in the DPCS CR2 lane and raw-common register space:

- Lane 2 RX link training and receiver state: BERT counters, CDR/DPLL control, adaptation controller settings, DFE/CTLE/VGA/attenuator state, slicer levels, and RX statistics.
- Lane 2 TX/RX analog override state: power, equalization, termination, calibration, VCO, signal detect, DAC selection, and analog test bus routing.
- Lane 3 lane/ASIC/TX state: override enable/value pairs, ASIC-facing TX/RX signals, TX power states, TX startup timing, DCC calibration access, lane statistics, and TX analog controls.
- Common PHY state: function reset, MPLL A/B clocking and spread-spectrum overrides, fractional-N controls, lane FSM extension data, RTUNE, HDMI mode, and TX PWM clock controls.

Most registers are 16-bit field layouts with explicit `RESERVED_*` masks. Several fields are named as override-value/override-enable pairs, which implies consumers must set both the value bitfield and the corresponding enable bit to take effect. Status, counter, and reserved fields are represented with the same macro style as writable controls, so access direction and side effects are not encoded here.

## Dependencies

- This header depends on the companion DPCS 4.2.2 register address/offset header for actual MMIO addresses. This chunk only defines bit positions.
- Consumers depend on AMDGPU/DC register helper conventions that pair `*_MASK` and `*__SHIFT` macros by exact generated names.
- Lane 2 and lane 3 blocks depend on external lane instance selection and base-address mapping; the repeated lane prefixes here do not define how software chooses a lane.
- Hardware sequencing is external. For example, CDR/DPLL, adaptation reset, power-state, MPLL override, and calibration fields likely require ordering, polling, or delays in code outside this header.
- Access semantics are external. The chunk cannot distinguish read-only status/counter fields from writeable control fields or sticky/write-clear status fields.

## Risks

- A wrong shift or mask would compile cleanly but corrupt hardware programming. Risk is highest in dense control registers such as RX adaptation, lane override, TX power-state, DCC DAC, and MPLL override fields.
- The line range splits complete register definitions. Tools or reviewers that process only this chunk can miss the `LBERT_CTL` shifts before line 50070 and the trailing `CMN_CTL_1` masks after line 52438.
- Repeated lane families are visually similar. Copy-generation mistakes between lane 2 and lane 3 fields, or between MPLLA and MPLLB common fields, would be hard to detect by compilation alone.
- Several fields have generic names such as `data`, `VAL`, `NC7_0`, reserved fields, and override enable/value pairs. String-based consumers need full register-qualified macro names to avoid collisions or false grouping.
- Reserved masks are exposed as public macros. Accidental writes using full mask sets could touch reserved bits unless consumers deliberately preserve or clear them according to hardware documentation.
- Status and counter macros do not encode volatility, clear behavior, saturation, overflow, or polling requirements. Driver logic must derive those semantics from register documentation or existing sequence code.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `DPCSSYS_CR2_LANE2_DIG_RX_LBERT_CTL`, including `MODE__SHIFT`, `SYNC__SHIFT`, and `RESERVED_15_5__SHIFT`; this chunk only has its masks.
- Earlier lane 2 RX groups before `LBERT_CTL`, including VCO calibration and XAUI comma mask context, are outside this chunk and should be reconciled in the file-level report.
- Lane 3 appears in this chunk beginning at `DPCSSYS_CR2_LANE3_DIG_ASIC_LANE_OVRD_IN`, so any lane 3 RX setup, CDR, DPLL, adaptation, or analog RX definitions before that point are in previous chunks.
- The chunk ends before `DPCSSYS_CR2_RAWCMN_DIG_CMN_CTL_1__TX_PWM_CLK_EN_OVRD_VAL_MASK`, `TX_PWM_CLK_EN_OVRD_EN_MASK`, and `RESERVED_15_13_MASK`; the next chunk is needed for the complete common control register.
- The next chunk likely continues with `DPCSSYS_CR2_RAWCMN_DIG_MPLL_STATE_CTL` and other raw-common DPCS controls, needed to understand MPLL state sequencing beyond the override fields visible here.
