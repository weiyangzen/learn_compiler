# Chunk Research: chunk_af158b2de079_0045

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 108965-111332

## Scope

This chunk is a generated-style AMD NBIO 6.1 register shift/mask header segment. It contains only C preprocessor `#define` constants and register-name comment markers; it defines no functions, structs, enums, storage, or executable logic.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3`, covers the rest of the visible `SUP_ANA`/`SUP_DIG_RTUNE` support-register fields, covers a large complete `LANE0` PHY field block, and then starts the corresponding `LANE1` block through the beginning of `LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2`.

Major visible areas:

- Tail of supervisor analog MPLLA ATB3 fields, then complete supervisor analog MPLLB, RTUNE, switch measurement, miscellaneous measurement, and bandgap field definitions.
- Supervisor digital RTUNE configuration, set-value, and status fields for RX, TX down, and TX up calibration/termination paths.
- `LANE0_DIG_ASIC_*` override and live ASIC-facing TX/RX fields, including lane loopback, TX/RX request/reset/rate/width/P-state, TX coefficients, RX equalization, CDR/VCO load values, status, and override outputs.
- `LANE0_DIG_TX_PWRCTL_*`, `LANE0_DIG_RX_PWRCTL_*`, `LANE0_DIG_RX_VCOCAL_*`, `LANE0_DIG_RX_CDR_*`, `LANE0_DIG_RX_DPLL_*`, `LANE0_DIG_RX_ADPTCTL_*`, and `LANE0_DIG_RX_STAT_*` fields for lane power sequencing, VCO calibration, clock/data recovery, DPLL bounds, receiver adaptation, and RX statistic collection.
- `LANE0_DIG_ANA_*` and `LANE0_ANA_*` fields that bridge digital control/status with analog TX/RX override, calibration, ATB measurement, DAC, AFE, slicer, phase, termination, and power-control registers.
- Beginning of `LANE1_DIG_ASIC_*` and `LANE1_DIG_TX_PWRCTL_*`, largely mirroring the earlier lane-0 ASIC and TX power-state definitions until the chunk ends mid-register.

## APIs And Macro Surface

The public surface is macro-only. Each hardware field is exposed through the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk has 2,156 `#define` entries under 212 register comment markers. Consumers use these constants with matching NBIO 6.1 register address/offset macros from sibling generated headers and with AMDGPU bitfield helpers or equivalent read-modify-write code.

Important macro families in this range include:

- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_*`: analog support controls and observation points for MPLLB enable/calibration/fb-clock/reset override, ATB voltage/current measurement selection, RTUNE DAC/mode/frc controls, switch measurement paths, and bandgap/vref/chop controls.
- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_DIG_RTUNE_*`: digital RTUNE skip/configuration, current status, RX/TX set values, and RX/TX status readbacks.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_ASIC_*` and `LANE1_DIG_ASIC_*`: ASIC-facing lane control, override, and status fields. These cover TX/RX reset, request, low-power detect, data enable, invert, P-state, rate, width, PLL select, RX detect, TX coefficients, beacon/VBOOST/IBOOST, RX CDR/VCO load values, equalizer fields, ACK/LOS/VALID/adaptation status, and loopback bits.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_TX_PWRCTL_*` and `LANE1_DIG_TX_PWRCTL_*`: TX power-state and power-up timing controls for P0/P0S/P1/P2, analog refgen, VCM hold, clock, word clock, reset, serial enable, digital clock, data enable, RX-detect allowance, and TX startup timing.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_RX_PWRCTL_*`: RX power-state and power-up control/timing fields for analog/digital clocks, reset, CDR, AFE/DFE adaptation, data enable, request, termination, phase, VCO wait, and reference-load timing.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_RX_VCOCAL_*`, `RX_CDR_*`, and `RX_DPLL_*`: VCO calibration controls/status, CDR hold/lock/lane-mode configuration, CDR status, DPLL frequency, and DPLL frequency-bound fields.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_RX_ADPTCTL_*`: receiver adaptation control and status fields for ATT/VGA/CTLE/DFE taps, bypass modes, adaptation intervals, slicer offsets, status latches, and reset configuration.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_RX_STAT_*`: RX statistic match/control/sample/count fields and comparator clock controls.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_ANA_*` and `LANE0_ANA_*`: digital-to-analog override outputs and analog TX/RX controls for TX term/EQ/VBOOST/IBOOST/ATB, RX power, DCC, CDR AFE, calibration muxing, ATB measurement, termination, slicer, DAC, IQ phase/sense, and analog status.

## Control Flow

There is no runtime control flow in this chunk. It is declarative register metadata.

The implied hardware flows are visible from the register grouping:

- Supervisor RTUNE and analog support fields let external code configure or inspect shared PHY analog resources before or during lane operation.
- Lane ASIC override/input/output groups support link bring-up and debug flows where software may force request/reset/rate/width/P-state, TX coefficients, loopback, VBOOST/IBOOST, RX equalizer, and CDR/VCO parameters, then observe ACK/LOS/VALID/adaptation status.
- TX and RX power-control groups encode power-state sequencing and timing. External code can program per-state enables and delays, then rely on hardware sequencing around refgen, VCM hold, clocking, reset, serial/data enable, RX detect, CDR, AFE/DFE adaptation, and termination.
- RX VCO, CDR, DPLL, and adaptation blocks provide calibration and tracking control/status surfaces likely polled or programmed by PHY initialization, retraining, diagnostics, or recovery paths.
- RX statistic blocks imply a measurement flow: configure masks/match criteria and sample counts, then read accumulated statistic counters or done bits.
- Analog override and ATB measurement fields expose manufacturing/debug/calibration paths that can force analog controls or select measurement nodes.

## State Represented

The chunk models bit-level hardware state for one DWC E12MP X4 PHY instance and its lane registers:

- Shared analog state: MPLLB enable/calibration/reset override, regulator and voltage measurement selections, RTUNE DAC/mode/frc state, switch measurement muxes, bandgap and vref controls, and reserved high-bit fields.
- Shared digital RTUNE state: skip-calibration control, raw RTUNE status, RX/TX set values, and RX/TX status readbacks.
- Lane control state: loopback, TX/RX reset/request, low-power detect, data enable, invert, rate, width, P-state, PLL selection, RX-detect request, beacon, disable, and termination mode.
- TX state: per-power-state enable bits, TX main/pre/post cursor values, IBOOST/VBOOST controls, TX analog/digital clocks, refgen, VCM hold, reset, serial enable, data enable, RX-detect allowance, term-code override, and power-up timing.
- RX state: power-state enable bits, CDR/DFE/AFE/adaptation controls, VCO calibration values/status, CDR lock and lane-mode controls, DPLL frequency bounds, equalizer and DFE tap settings/status, slicer offsets, RX data/valid/LOS/adaptation status, and statistic counters.
- Analog/debug state: ATB muxing/measurement, DAC controls, IQ phase/sense, DCC override, calibration muxes, RX/TX power overrides, analog status words, and multiple reserved fields.

Most masks indicate 16-bit register fields. Many registers include explicit `RESERVED_*` macros for unused bits, which callers should preserve rather than write with arbitrary values.

## Dependencies

This header segment depends on the broader generated AMD ASIC register ecosystem:

- Matching NBIO 6.1 register offset/address definitions are required to turn these field masks into actual MMIO accesses.
- AMDGPU code must use the same macro naming convention and bitfield helper expectations when composing, updating, or extracting field values.
- Correctness depends on the hardware specification and the generator inputs that produced both this `*_sh_mask.h` file and its matching address headers.
- Adjacent chunks are required for complete register definitions at both boundaries because this range starts and ends inside individual register blocks.

No local include, type, function, global variable, or runtime dependency is introduced by this chunk itself.

## Risks

- The chunk begins mid-register at `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3__override_amp_atb__SHIFT`; the register comment and earlier `force_fine_high`/`force_fine_low` shift definitions are outside this range, while their masks are inside it.
- The chunk ends mid-register after `DWC_E12MP_PHY_X4_NS_X4_3_LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2__TX_P2_ANA_VCM_HOLD_MASK`; the remaining P2 masks and following lane-1 power/timing definitions are outside this range.
- Lane-0 and lane-1 blocks are mechanically similar but not completely visible in one chunk. A generator mismatch or lane-number copy error would compile cleanly while programming the wrong hardware field.
- The header does not encode access semantics. Names such as `*_STAT`, `*_ACK`, `*_DONE`, `*_OVRD`, `*_EN`, `*_RESET`, and timing fields imply read-only, writeable, sticky, self-clearing, or sequencing-sensitive behavior that must be confirmed in the register spec or consumers.
- The exposed analog, ATB, ATE-like, DAC, DCC, slicer, and calibration fields can disturb PHY bring-up or signal quality if used outside controlled initialization/debug paths.
- Multi-bit fields provide placement only, not valid encodings or ranges. Examples include `RATE`, `WIDTH`, `PSTATE`, TX cursor values, VCO load values, DPLL frequency bounds, adaptation intervals, DFE tap values, slicer offsets, and RTUNE set/status values.
- Reserved masks are visible and may tempt full-register writes. Consumers should preserve reserved bits during read-modify-write sequences unless the hardware specification explicitly says otherwise.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3`, including its register marker and the missing leading shift definitions.
- Previous chunk: needed to understand the preceding MPLLA supervisor analog block and compare MPLLA/MPLLB field symmetry.
- Next chunk: needed to complete `DWC_E12MP_PHY_X4_NS_X4_3_LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2` and continue lane-1 TX/RX power, calibration, analog, and adaptation definitions.
- Next chunk: needed to determine whether lane-1 fully mirrors the lane-0 register families covered here and where lane-2 definitions begin.
- External consumers: needed to identify which fields are actively used by driver code, which are debug-only, which are read-only status, and which require special write-one-to-clear or timing-sensitive sequencing.
