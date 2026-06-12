# Chunk Research: chunk_29ec6cb61271_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 88324-90808

## Scope Notes

This chunk is part of the generated AMD DCN 3.2.0 shift/mask header. It contains C20 PHY register field constants, mostly for `CR0` raw lane 0 always-on RX digital calibration/adaptation controls, lane 0 and lane 1 pipe message-bus PHY controls, and the beginning of `CR1` supervisor digital PLL/control registers.

There are no C functions, structs, enums, typedefs, or executable statements in this range. The exposed API surface is entirely preprocessor constants using the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention. The range starts inside `C20_PHY_CR0_RAWLANEAONX_DIG_RX_STARTUP_CAL_ALGO_CTL_1` and ends inside `C20_PHY_CR1_SUP_DIG_MPLLB_UPLL_PWR_CTL_STAT`, so both boundary registers are incomplete in this chunk.

## APIs And Register Field Constants

The first large API family is `C20_PHY_CR0_RAWLANEAONX_DIG_RX_*`, describing lane-0 RX calibration and adaptation fields:

- Startup and continuous algorithm controls expose skip bits for AFE, phase, DFE, DCC, ref-level, VGA, IQ, FOM, margining, reload, and TX increment/decrement paths.
- Fast flag registers expose expedited RX startup, adaptation, continuous calibration/adaptation, power-up, VCO calibration, and VCO wait behavior.
- VDAC/IDAC offset registers cover VGEN, reference, extended/even/odd reference, DFE even/odd high/low paths, AFE ATT/CTLE/VGA/buffer controls, setup reference controls, and VDAC range selection.
- IQ and DCC calibration registers expose divisors, max/min/reset/adjust fields, per-bank DCC control/range/full/half data/bypass/phase values for banks 0 through 3, per-bank IQ calibration and calibration-done flags, and aggregate DCC/IQ code readbacks.
- Adaptation result registers expose limits, error/slicer mode, per-bank ATT/VGA/CTLE/DFE tap 1-5 values, DFE tap1 offsets for data/error even/odd high/low paths, tap-offset valid flags, IQ and reference-error adaptation values, and per-bank adaptation-done flags.
- TX feedback and adaptation control registers expose EQ direction/polarity, pre-divider and threshold controls, adaptation state machine knobs `ADPT_CTL_0` through `ADPT_CTL_28`, margin range, CDR detector/recovery timing, override input/output fields, PMA override output, and visible RX input/output status fields.

The second API family is under the `c20_phy_lane0_pipe0_rdpcspipemsgbusind` and `c20_phy_lane1_pipe0_rdpcspipemsgbusind` address blocks:

- Lane 0 and lane 1 define parallel `C20_PHY_LANE{0,1}_PIPE0_UPCSLANE_PIPE_LPC_PHY_*` mask/shift constants.
- RX-side pipe controls include margin control, elastic buffer control, RX control registers, LFPS and VDR custom rate/width controls, and recalibration/deskw enable/skip/force/override controls.
- TX-side controls include standard and HDP TX control registers, VDR pre/main/post override controls, second override banks, and HDP-specific VDR pre/main/post overrides.
- VDR indirect access helpers are represented as field constants for write/read address high/low and write/read data high/low registers.

The final API family begins the `c20_phy_cr1_rdpcspipecrind` address block:

- Supervisor digital ID, refclk override, HDMI override, MPLLA/MPLLB override, ASIC input, ASIC output, level, termination offset, and miscellaneous supervisor fields are exposed.
- MPLLA and MPLLB fields include divider clock, bandwidth, VCO, spread-spectrum clocking, and calibration override input/ASIC input groups.
- RTUNE fields expose config, status, RX/TX set values, RX/TX status, TX termination code, and fast flags.
- Clock/reset fields expose bandgap and reference power-up timings and bandgap state/status fields.
- MPLLA power-control/calibration fields cover calibration override/skip/external calibration, FSM status, power-up timings, tune values, skip-cal tune values, coarse FSM config ranges, short/long gearshift/output delays, SSC fractional/ramp overrides, and SSC config.
- The chunk reaches the beginning of MPLLB UPLL power-control fields: calibration control 0/1 and the first visible fields of `MPLLB_UPLL_PWR_CTL_STAT`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header makes the generated constants available at compile time. Runtime code elsewhere is responsible for selecting the matching register address or indirect selector, reading a register, applying the `*_MASK` and `*__SHIFT` constants, and writing updated values back in the correct hardware order.

The visible ordering is generated and linear. Comment lines name register groups and address blocks; each group is followed by its field shift constants and corresponding raw masks. Repeated banked and lane-specific blocks rely on naming symmetry rather than C language structure.

## State And Data Model

The state represented here is hardware register state for C20 PHY RX calibration/adaptation, per-lane pipe PHY controls, and CR1 supervisor PLL/tuning logic. The header itself owns no storage and mutates no state.

Most registers in this region are 16-bit style fields with masks such as `0x0001L`, `0x00FFL`, `0xFF00L`, or full high-bit ranges such as `0x8000L`. The generated fields divide state into single-bit enables/status flags, packed small numeric controls, calibration result codes, timing counters, and reserved bit ranges.

Several state models are repeated:

- Banked RX calibration/adaptation state uses banks 0 through 3 for DCC/IQ calibration and banks 0 through 1 for many adaptation outputs.
- Lane pipe state is duplicated for lane 0 and lane 1 with the same logical register names but different generated prefixes.
- MPLLA and MPLLB supervisor state follows similar PLL power/calibration naming, but the chunk only includes a fuller MPLLA sequence and an incomplete start of the MPLLB status block.

## Dependencies

This chunk depends structurally on the rest of `dcn_3_2_0_sh_mask.h` for the include guard, earlier register groups, and later continuation of the final register. It depends semantically on the matching DCN 3.2.0 offset/register-address definitions, especially the companion `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, which supplies the register offsets or indirect address selectors that pair with these shift/mask constants.

Runtime dependencies are outside this generated header. AMDGPU Display Core and PHY/link-training code must provide register I/O helpers, indexed-address/message-bus access sequencing, locking, delays, and hardware-specific ordering around calibration, adaptation, PLL power, and override operations.

The constants also depend on the hardware register specification from which this generated header was produced. Reserved fields, reset values, read/write permissions, side effects, and timing requirements are not encoded in this chunk.

## Risks And Edge Cases

- The requested range starts with only the tail masks for `C20_PHY_CR0_RAWLANEAONX_DIG_RX_STARTUP_CAL_ALGO_CTL_1`; its comment and shift fields are in the previous chunk.
- The requested range ends after only the first three shift fields of `C20_PHY_CR1_SUP_DIG_MPLLB_UPLL_PWR_CTL_STAT`; the remaining shifts and all masks for that register continue in the next chunk.
- These macros are compile-time constants only. Mixing a mask from one lane, bank, PLL, or address block with another block's register address will compile but can manipulate the wrong hardware field.
- Many groups are highly repetitive. Copy/paste mistakes across `BANK_0` through `BANK_3`, `LANE0` versus `LANE1`, or `MPLLA` versus `MPLLB` are hard to detect by type checking because every field is a preprocessor macro.
- Reserved masks are visible throughout the chunk. Driver code should preserve reserved bits unless the hardware programming guide explicitly says otherwise.
- Calibration and PLL fields include done/status bits, override enables, skip bits, power-up timing fields, and FSM state fields. Incorrect sequencing around these constants can cause link-training, signal-detect, RX adaptation, or PLL lock failures even when the bit masks themselves compile cleanly.
- Mask literals use an `L` suffix. Consumers should use appropriately sized unsigned register variables and helper macros to avoid sign, promotion, or truncation surprises when combining high-bit masks.
- Hand editing this generated ASIC header is risky: one incorrect shift or mask can silently corrupt low-level display PHY programming.

## Unresolved Cross-Chunk References

- Earlier lines contain the start of `C20_PHY_CR0_RAWLANEAONX_DIG_RX_STARTUP_CAL_ALGO_CTL_1`, including its register comment and the shift definitions for fields whose masks are visible at the top of this chunk.
- Earlier chunks also provide surrounding CR0 raw-lane RX startup context before the adaptation, continuous calibration, offset, DCC/IQ, adaptation, override, and status groups summarized here.
- Later lines contain the rest of `C20_PHY_CR1_SUP_DIG_MPLLB_UPLL_PWR_CTL_STAT`, including additional shifts and all masks for the MPLLB UPLL power-control status register.
- Later chunks likely continue the MPLLB UPLL power-control timing/tune/SSC pattern analogous to the fuller MPLLA sequence visible in this chunk.
- Register offset macros, indirect addressing details, reset values, and actual use sites are outside this chunk and must be resolved from the matching DCN 3.2.0 offset header and AMDGPU/DC implementation files.
