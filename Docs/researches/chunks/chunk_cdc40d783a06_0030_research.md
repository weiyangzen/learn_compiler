# Chunk Research: chunk_cdc40d783a06_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 69135-71503

## Scope

This chunk is a middle slice of AMD DPCS 4.2.0's generated `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for DPCS CR3 lane registers. There are no functions, structs, enums, storage definitions, runtime branches, or direct MMIO operations in this range.

The visible range starts inside the mask list for `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0S`, then covers the remainder of many Lane2 digital/analog TX/RX field definitions, transitions into Lane3 digital ASIC override/input/output definitions, covers Lane3 TX power control, Lane3 RX statistics, and ends inside `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0`. Within the requested lines there are 2,134 `#define` lines, 1,074 `__SHIFT` constants, 1,071 `_MASK` constants, and 235 register comment headers.

## APIs And Register Macro Surface

The public API surface is the macro namespace consumed by AMDGPU register helpers and token-pasting register tables. Each visible register field is exposed as a pair shaped like:

- `DPCSSYS_CR3_LANE*_...__FIELD__SHIFT`
- `DPCSSYS_CR3_LANE*_...__FIELD_MASK`

The Lane2 digital TX power-control surface includes:

- TX power states `TX_PSTATE_P1` and `TX_PSTATE_P2`, plus the tail masks for `TX_PSTATE_P0S`.
- Per-state enable/reset bits such as analog refgen, VCM hold, analog clock, word clock, analog reset, serial enable, digital clock, data enable, RX-detect allowance, DCC compensation calibration, and in P2 `ALLOW_VBOOST`.
- TX power-up timing registers `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_5` for refgen/clock timing, VCM-hold timing, VBOOST disable timing, RX-detect timing, reset timing, serial-enable timing, skip bits, and `DTB_SEL`.
- DCC DAC programming and acknowledgement registers: `DCC_CR_BANK_ADDR`, `DCC_CR_BANK_DATA`, `DCC_DAC_CTRL`, `DCC_DAC_RANGE`, `DCC_DAC_SEL`, `DCC_DAC_ACK`, and `DCC_DAC_ADDR`.
- TX clock alignment and LBERT controls: `TX_CLK_ALIGN_TX_CTL_0` and `TX_LBERT_CTL`.

The Lane2 digital RX surface includes:

- RX power states `RX_PSTATE_P0`, `P0S`, `P1`, and `P2`, with AFE, clock regulator, analog clock, deserializer, CDR, VCO reset/calibration/continuous-calibration, and digital-clock controls.
- RX power-up timing registers for AFE, clock, CDR, VCO calibration, deserializer, and skip controls.
- VCO calibration control, timing, and status registers: `RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` through `_1`, and `RX_VCO_STAT_0` through `_2`.
- RX alignment and test fields such as `RX_ALIGN_XAUI_COMM_MASK`, `RX_LBERT_CTL`, and `RX_LBERT_ERR`.
- CDR/DPLL fields in `RX_CDR_CDR_CTL_0` through `_4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and DPLL frequency bounds.
- Adaptation-control fields in `RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset configuration, ATT/VGA/CTLE/DFE tap status, slicer controls, DFE DAC offsets, DAC control selectors, and adaptation CR-bank address/data registers.
- RX statistic/match-counter fields in `RX_STAT_*`, including load values, data masks, match controls, statistic enables, sample counters, statistic counters 0-6, calibration comparator clock controls, delayed data/scope controls, valid-loss clear, and statistic stop.
- MPHY RX low-speed/PWM and term controls.

The Lane2 digital analog-override surface includes:

- TX override outputs for analog clocks, data enable, refgen, VCM hold, MPLL clock enables, reset, serial enable, data rate, div4, RX detect, and override enable.
- TX termination, termination clock, equalization override, DCC DAC override, and alternate TX override outputs.
- RX override outputs for analog control, RX power, VCO, calibration, DAC selection, AFE ATT/VGA, CTLE, scope, slicer, IQ phase/sense, calibration DAC enable, phase-adjust clock, and analog-signal-change enables.
- Analog status fields for TX/RX detect results, loopback/clock-loopback, RX calibration/scope status, TX DCC calibration result, EQ mux, RX AFE/slicer/DAC status, and analog override status.
- MPHY and signal-detect override outputs.

The Lane2 analog register surface includes direct analog TX/RX field definitions:

- TX measurement, power override, alternate bus, ATB controls, DCC DAC/control, termination code/control/clock, and miscellaneous/reserved TX registers.
- RX clock, CDR/deserializer, slicer, power control, squelch, calibration, ATB/regref/measurement/force, and reserved RX registers.

The Lane3 surface begins at `DPCSSYS_CR3_LANE3_DIG_ASIC_LANE_OVRD_IN` and includes:

- Lane3 ASIC lane/TX/RX override input and output definitions, including override enables, power-state inputs, TX rate/width/margins/swing/deemphasis, equalization control, RX detect, PHY status, pipe controls, and ASIC-side lane/TX/RX inputs and outputs.
- Lane3 TX power-control registers analogous to the Lane2 TX P-state, power-up timing, DCC DAC, TX clock-align, and TX LBERT groups.
- Lane3 RX statistic registers analogous to Lane2 `RX_STAT_*`.
- The start of Lane3 digital analog TX override and status definitions: TX override output, TX term/equalization override outputs, and the beginning of `DIG_ANA_STATUS_0`.

## Control Flow

There is no executable control flow in this chunk. The macros influence runtime behavior only when included by AMDGPU code that computes field values for register read/modify/write helpers.

The implied consuming flow is:

1. DPCS 4.2.0 code includes this generated mask header with the matching register offset/address header.
2. Register access macros paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols.
3. Callers shift field values by the `__SHIFT` constant and mask or update them with the `_MASK` constant.
4. The resulting values are used in MMIO writes, field updates, polls, or status extraction for lane power sequencing, link training, calibration, analog overrides, LBERT testing, RX adaptation, and statistic collection.

Sequencing, locking, polling timeouts, access permissions, and error handling are not represented here. They must be supplied by the surrounding AMDGPU DPCS, PHY, link-training, or display code.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines compile-time constants that describe hardware register bit layout.

The hardware state controlled or observed by consumers includes:

- Lane2 TX/RX power-state and power-up timing state, including analog and digital clock gates, resets, data enables, RX detect, VBOOST, VCM hold timing, and DCC calibration enables.
- Lane2 RX CDR, DPLL, VCO calibration, adaptation, slicer, DFE, CTLE, ATT, VGA, and statistic-counter state.
- Lane2 and Lane3 TX test/diagnostic state such as LBERT controls, DCC DAC selection/acknowledgement, and clock-alignment FIFO bypass/shift settings.
- Lane2 analog override and direct analog state for TX termination, equalization, DCC, RX AFE, RX calibration, signal detect, MPHY, ATB measurement, and status readback.
- Lane3 ASIC lane/TX/RX override state and Lane3 TX power-control/RX-statistic state.

Many fields named `RESERVED_*` are still assigned masks and shifts. Consumers should treat them as generated documentation of occupied bit positions, not as safe configuration API unless hardware documentation says otherwise.

## Dependencies

This header fragment depends only on the C preprocessor and the surrounding include guard, but it is meaningful only with generated DPCS 4.2.0 register offsets and the AMDGPU register helper conventions.

Important external dependencies include:

- The matching DPCS 4.2.0 offset/address header that defines the MMIO addresses for the same `DPCSSYS_CR3_LANE*_*` register names.
- AMDGPU/DC register helper macros that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Display PHY/DPCS/link code that owns sequencing for TX/RX P-state transitions, RX adaptation, VCO/CDR/DPLL calibration, DCC DAC access, LBERT, and statistic collection.
- Hardware register database or ASIC documentation for reset values, read/write permissions, write-one-to-clear behavior, self-clearing bits, and reserved-bit requirements. These details are not encoded by the mask names alone.
- Neighbor lane chunks in the same generated file. Lane2 and Lane3 are repeated hardware instances, and much of the visible surface mirrors earlier or later lane definitions.

## Risks And Invariants

- Exact generated bit layout is the primary invariant. A wrong shift or mask can compile cleanly while causing a write to the wrong hardware field or corrupting an adjacent field.
- Shift/mask pairs must stay synchronized. The macro naming convention is part of the API; token-pasting consumers can fail to compile or silently use the wrong field if names are edited manually.
- This requested range starts in the middle of `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0S`; only tail masks are visible here, while the associated shifts and earlier masks are outside the chunk.
- This range ends in the middle of `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0`; only the initial shifts and first masks for that register are visible here.
- Many register groups are repeated per lane. Copying a Lane2 field name or mask into a Lane3 table, or vice versa, can compile but target the wrong physical lane.
- Status, acknowledgement, reset, override-enable, and self-clearing fields cannot be classified safely from this file alone. Names such as `ACK`, `DONE`, `STATUS`, `RESET`, `CLR`, and `*_OVRD_EN` signal likely access-type constraints that must be confirmed in consuming code or hardware docs.
- High-bit masks are `L`-suffixed integer constants. New consumers should follow the existing AMD register helper patterns to avoid signedness-sensitive arithmetic or truncation.
- Reserved masks appear throughout the chunk. Read-modify-write helpers must preserve reserved fields unless the hardware contract explicitly allows programming them.

## Unresolved Cross-Chunk References

- Lines before 69135 contain the beginning of `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0S`, including its comment header, shifts, and earlier masks.
- Lines after 71503 contain the remainder of `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0`, subsequent Lane3 analog/RX/MPHY/status definitions, and the rest of the generated header.
- Register offsets, base addresses, reset values, and access semantics are outside this `*_sh_mask.h` chunk and must be resolved from the matching offset header, generated register database, and AMDGPU implementation files.
- Runtime control paths for DPCS lane programming are not visible here. Any sequencing described above is inferred from generated field names and common AMD register-header conventions.
