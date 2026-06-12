# Chunk Research: chunk_81b97d507c4f_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 48810-51250

## Scope

This chunk is a middle slice of the generated DPCS 3.1.4 shift/mask header for AMD display hardware. It contains C preprocessor constants only: register comments followed by `__SHIFT` and `_MASK` macros for bitfields. There are no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range.

The range starts inside the previous `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL` register group, carrying only the trailing `TRIGGER_ERR`, `PAT0`, and reserved masks. It then covers a large CR2 lane register area for RX power sequencing, VCO calibration, CDR, RX adaptation, statistics, analog overrides/status, RAWLANE PCS/PMA cross-fabric control, FSM flags, interrupts, TX/RX control, and ATE overrides. Near line 51050 it changes address block to `dpcssys_dcio_dcio_dispdec`, covering global DCIO/UNIPHY link and reset fields. It ends at the first shift macro of the next address block, `dpcssys_dcio_dcio_chip_dispdec`, leaving `DC_GPIO_GENERIC_MASK` incomplete.

## APIs And Data Defined

- Public API surface is 2,146 visible `#define` constants: 1,072 `__SHIFT` macros and 1,074 `_MASK` macros.
- Macros follow the generated field naming pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Most CR2 lane definitions are 16-bit register fields with masks ending in `L`, such as `0x0001L`, `0xF800L`, or `0xFFFFL`.
- The DCIO/UNIPHY portion uses 32-bit masks for display controller and PHY routing registers, such as `0x03000000L`, `0xFF000000L`, and reset bits through `0x00020000L`.
- This header supplies bit positions and masks only. Register offsets are in the matching `dpcs_3_1_4_offset.h`, for example `ixDPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, `ixDPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, and `regUNIPHYA_CHANNEL_XBAR_CNTL`.

Major visible register families include:

- RX power-state and power-up timing: `DPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, and `RX_PWRUP_TIME_1` through `RX_PWRUP_TIME_3`.
- RX VCO calibration and status: `RX_VCO_CAL_CTRL_0` through `CTRL_2`, `RX_VCO_CAL_TIME_0/1`, and `RX_VCO_STAT_0` through `STAT_2`.
- RX alignment, LBERT, CDR, and DPLL fields: XAUI comma mask, LBERT control/error, CDR controls/status, and DPLL frequency bounds.
- RX adaptation and statistics: `ADPT_CFG_0` through `ADPT_CFG_9`, reset/status fields for ATT/VGA/CTLE/DFE taps, DFE/slicer offsets, CR bank address/data, statistical match controls, statistic counters 0-6, sample counts, and stop controls.
- MPHY and analog lane overrides/status: TX/RX analog override outputs, termination-code overrides, TX equalization controls, RX power/VCO/calibration/DAC/AFE/scope/slicer controls, analog status registers, signal-detect overrides, and TX DCC DAC overrides.
- Low-level raw lane PCS/PMA cross-fabric registers: TX/RX override inputs and outputs, PCS input/output mirrors, RX adaptation acknowledgement/FOM, TX pre/main/post direction fields, lane number, ATE overrides, PMA TX/RX request/reset/data-enable/loopback overrides, RTUNE, and MPHY/PMA override bridges.
- Lane FSM and interrupt controls: FSM override/jump/status registers, fast-calibration/adaptation flags, common calibration status, CR locks, TX DCC status, IRQ latch/clear/mask registers, lane transceiver-mode IRQs, PH2 calibration IRQs, loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQs.
- Global DCIO and UNIPHY controls: `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `UNIPHYA/B/C_LINK_CNTL`, channel crossbars for UNIPHYA through UNIPHYE, `DCIO_WRCMD_DELAY`, pin straps, intercept state, backlight PWM frame-start selection, GSL/genlock/swaplock pad controls, and `DCIO_SOFT_RESET`.

## Control Flow

There is no runtime control flow in this chunk. The constants affect execution indirectly through code that includes this header and uses token-pasting register-field macros to assemble read/modify/write operations.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes `dpcs/dpcs_3_1_4_sh_mask.h` together with related generated register headers.
2. Register table macros pair `reg*` or `ix*` offsets from `dpcs_3_1_4_offset.h` with field masks and shifts from this header.
3. Register helpers use the `*_MASK` value to preserve unrelated bits and the `__SHIFT` value to position a field value before MMIO writes or after MMIO reads.
4. Hardware-side state machines then interpret the programmed fields for lane power sequencing, calibration, interrupt handling, PHY routing, and resets.

Because this is a generated macro API, control-flow risk comes from consumers silently programming the wrong hardware field if a mask or shift is wrong, not from branches in this file.

## State And Data Effects

- The chunk has no mutable software state and performs no I/O itself.
- Consumers use these constants to modify hardware register state for DPCS CR2 lanes, RAWLANE PCS/PMA bridges, lane FSMs, IRQ routing, DCIO clocks, UNIPHY channel routing, and soft resets.
- RX power and timing fields control analog AFE, voltage regulator clocking, deserializer/CDR enables, VCO reset/calibration, continuous calibration, digital clock enables, and fast-start timing.
- VCO/CDR/DPLL fields expose calibration knobs, status bits, frequency tune/count values, phase/frequency update gains, and frequency bounds.
- Adaptation/statistics fields expose lane equalization and measurement state: ATT/VGA/CTLE/DFE control/status, slicer levels, statistical match patterns, sample counts, and statistic counters.
- Analog override fields can bypass normal lane FSM ownership by forcing TX/RX analog enables, resets, data rate, termination, equalization, signal detect, DCC DAC controls, loopback, and PWM/MPHY state.
- RAWLANE PCS/PMA override fields bridge software, PCS, PMA, ATE, and FSM ownership of lane reset/request, P-state, low-power disable, rate, width, MPLL state, data enables, loopback, VBOOST/IBOOST, RX valid, and term/equalization controls.
- DCIO/UNIPHY fields affect global display I/O state, including channel inversion, channel crossbar source selection, pinstrap interpretation, intercept state visibility, GSL/genlock/swaplock pad routing, and soft reset bits for UNIPHY, DSYNC, and power sequencer blocks.

## Dependencies

- Direct include dependency found in this repository: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes this header.
- Matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`; this chunk's field macros are not useful for MMIO access without those `reg*` and `ix*` addresses.
- Field access depends on AMD display register macros that paste register and field tokens, including local conventions such as `*_SF`, `LE_SF`, `REG_FIELD_VALUE`, `REG_SET`, `REG_UPDATE`, or related display-core helpers.
- Neighbor ASIC headers such as `dpcs_4_2_0_sh_mask.h`, `dcn_4_1_0_sh_mask.h`, and older DCE/DCN headers contain similar field names but different generated placement and sometimes wider masks. They are references for pattern comparison, not substitutes for this ASIC contract.
- The semantics of reserved fields, field reset values, and legal enumerations are not present here; they depend on the hardware register database and display driver programming sequences.

## Risks And Invariants

- Generated-register fidelity is the key invariant. A one-bit error in a `__SHIFT` or `_MASK` macro can corrupt adjacent hardware fields during read/modify/write operations.
- `__SHIFT` and `_MASK` definitions must stay paired by exact token names. Token-pasting users depend on spelling and suffix conventions, not just numeric values.
- Reserved masks are part of the generated contract. Consumers must not infer that reserved bits are safe to write just because this file names their masks.
- The chunk starts mid-register at `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL`, so local analysis will see mask macros without corresponding shift macros in this range.
- The chunk ends after `DC_GPIO_GENERIC_MASK__DC_GPIO_GENERICA_MASK__SHIFT`, so local analysis will see a shift macro without its matching mask or sibling fields.
- Several control groups expose override enable/value pairs. Incorrectly setting an override enable while leaving a stale override value can force lane reset, request, rate, data-enable, calibration, loopback, or termination behavior away from normal FSM ownership.
- IRQ latch, clear, and mask registers use near-identical names. Mixing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields can create missed interrupts or uncleared pending state.
- Similar UNIPHY channel crossbar groups repeat across A/B/C/D/E. Copying a mask from one group to another may compile but route the wrong PHY/channel if the offset side is mismatched.
- Some registers define only reserved or no-connect fields in this range. Automated validation should not treat low information density as dead code; these are still part of the generated address map.

## Unresolved Cross-Chunk References

- Lines immediately before 48810 contain the `DPCSSYS_CR2_LANEX_DIG_TX_LBERT_CTL` comment and its `MODE`, `TRIGGER_ERR`, `PAT0`, and reserved shift definitions plus `MODE_MASK`.
- Lines after 51250 contain the rest of `DC_GPIO_GENERIC_MASK` and the remaining `dpcssys_dcio_dcio_chip_dispdec` address block.
- Register offsets, base indexes, and indirect-indexing details are outside this chunk in `dpcs_3_1_4_offset.h`.
- Actual programming sequences for these fields are outside this header, primarily in DCN 3.1.4 resource/link-encoder/PHY setup code and shared AMD display register helper code.
- Hardware reset values, access types, side effects, and legal enumerations are not present in the generated shift/mask header and must be resolved from the register database or from consuming driver code.
