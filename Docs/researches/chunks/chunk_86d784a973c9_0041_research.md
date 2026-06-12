# Chunk Research: chunk_86d784a973c9_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 95335-97758

## Scope

This chunk is a generated AMD DPCS 4.2.2 shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or include directives are introduced in this range. The visible range has 2,085 `#define` lines grouped under 339 register-comment blocks.

The chunk begins in the middle of `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_TX_PCS_IN`, after the earlier `RESET`, `REQ`, `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLLB_SEL`, and `MPLL_EN` shift definitions that are in the previous chunk. It continues through the rest of RAWLANE3 PCS, FSM, IRQ, PMA, TX, and RX control/status field definitions. It then enters repeated always-on lane register blocks for `RAWAONLANE0`, `RAWAONLANE1`, and the beginning of `RAWAONLANE2`. The chunk ends mid-register in `DPCSSYS_CR4_RAWAONLANE2_DIG_RX_OVRD_OUT_2`, after the first five shift definitions.

## APIs And Data Defined

The public API surface is a set of token-pasteable bitfield constants named:

- `DPCSSYS_CR4_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR4_<REGISTER>__<FIELD>_MASK`

These macros provide field bit positions and masks for 16-bit DPCS PHY control/status registers. Consumers pair them with the corresponding offset macros from DPCS offset headers and AMD register access helpers that shift, mask, read, write, or update hardware MMIO fields.

Major visible register families are:

- `RAWLANE3_DIG_PCS_XF_*`: PCS transmit/receive overrides, PCS input/output handshakes, RX adaptation acknowledgements/FOM, lane-number and reserved registers, ATE override controls, RX equalization overrides, termination controls, loopback controls, master MPLL loop controls, and extra TX/RX override fields.
- `RAWLANE3_DIG_FSM_*`: firmware/finite-state-machine override, memory/status monitors, fast calibration/adaptation flags, common calibration status, lock bits, TX DCC flags/status, OCLA capture controls, TX EQ update flag, and RX IQ phase offset.
- `RAWLANE3_DIG_IRQ_CTL_*`: one-bit interrupt status and clear fields for reset/req/rate/pstate/adaptation/phase2-calibration/loopback/DCC/TX events, plus aggregate interrupt mask registers.
- `RAWLANE3_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX/MPHY override and PMA input/output fields, including TX boost/tuning, RX enable/status, MPLL state, RTUNE control, SUP controls, and RX adaptation outputs.
- `RAWLANE3_DIG_TX_CTL_*` and `RAWLANE3_DIG_RX_CTL_*`: TX/RX FSM enable/status fields, TX clock control, DCC continuous status, RX LOS mask/data enable override, continuous adaptation/offcan status, and OCLA/UPCS OCLA controls.
- `RAWAONLANE0_DIG_*` and `RAWAONLANE1_DIG_*`: repeated always-on lane analog/adaptation/calibration definitions, including AFE IDAC offsets, DFE offsets/reference levels, phase adjust maps, coarse MPLL tuning, power-up done bits, adaptation outputs, fast flags, DFE tap values, slicer controls, common calibration status, generic adaptation control registers, MPLL disable, TX/RX overrides, signal-detect filtering/calibration/output override, DCC calibration code banks, firmware config, lane transceiver mode, and TX DCC config.
- `RAWAONLANE2_DIG_*`: the same repeated pattern starts for lane 2, covering AFE/DFE/phase/MPLL/adaptation/fast-flag/slicer/common-calibration/override/status fields through the beginning of `RX_OVRD_OUT_2`.

Most register groups define a symmetric pair of constants per field: one `__SHIFT` macro and one `_MASK` macro. Multi-bit fields are represented by a low-bit shift and a contiguous hex mask, for example rate, width, PSTATE, boost levels, DFE tap values, calibration codes, and aggregate fast-flag or IRQ-mask registers. Single-bit fields use one-bit masks.

## Control Flow

There is no direct runtime control flow in this chunk. Its data influences control flow indirectly through generated register programming tables and MMIO helper calls in AMDGPU display/PHY code:

1. Driver code selects a DPCS register offset for CR4/lane-specific hardware.
2. The field macro names from this header are used to build shifted/masked values.
3. MMIO helpers read, write, or update register fields.
4. The hardware reacts by changing PHY PCS/PMA/FSM/IRQ/calibration behavior.

Visible control/state-machine concepts in the field names include request/ack handshakes (`REQ`, `ACK`), reset control, rate/width/PSTATE programming, MPLL A/B selection and enable/state, RX/TX detect requests and results, continuous/offcan adaptation state, fast calibration/adaptation bypass flags, IRQ set/clear/mask flows, and OCLA capture control. Those are hardware state-machine controls, not C branches.

## State And Data Effects

This chunk has no mutable C state. The macros describe bit-level access to hardware state maintained by the DPCS block.

Hardware state represented here includes:

- PCS TX/RX mode state: reset, request, low-power detect, link rate, width, PSTATE, TX/RX data enable overrides, async/beacon controls, and TX/RX loopback controls.
- PLL and clocking state: MPLL A/B selection, enable, master loop status, coarse tuning, MPLL disable bits, TX DCC controls, VCO/ref load override fields, and TX clock enable/status fields.
- RX adaptation and equalization state: AFE/DFE enable, adaptation request/continuous controls, adaptation done/ack/FOM, CTLE/VGA/attenuation values, DFE tap/reference/offset values, slicer controls, phase adjust maps, and IQ phase offset.
- Calibration state: fast-startup, RX power-up, VCO wait/calibration, AFE/DFE/bypass/reference/IQ/DCC/VPHUD/VREF/signal-detect calibration flags, common MPLL/RCAL status, and generic `ADPT_CTL_0` through `ADPT_CTL_7` values.
- Interrupt state: raw status bits, clear bits, and masks for RX/TX reset/request/rate/pstate/adaptation/phase2/DCC/loopback events.
- Signal-detect and termination state: LOS mask count, PMA SQ thresholds/responses/weakkeep/polarity/enable overrides, VREFGEN/termination overrides, LF/HF signal-detect filter and calibration fields.

Because these constants are compile-time field definitions, any data effect happens only when another translation unit uses them in register access code.

## Dependencies

- The enclosing header is guarded by `_dpcs_4_2_2_SH_MASK_HEADER`; the guard opens near the top of the file and closes far after this chunk.
- Offset/address selection is external. Matching register address macros for DPCS versions live in generated `*_offset.h` files, while this chunk only supplies masks and shifts.
- Consumers depend on AMDGPU register-helper macros/functions that combine offset, mask, and shift constants. Those helpers are outside this chunk.
- The naming convention is shared with neighboring generated DPCS headers such as `dpcs_4_2_0_sh_mask.h`; many fields have near-identical layouts across CR instances and ASIC revisions, but this file is the DPCS 4.2.2 contract.
- The CR4 and lane indices embedded in names are semantic. `RAWLANE3`, `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` are distinct hardware instances even when field layouts repeat.

## Risks And Invariants

- Exact macro spelling is part of the API. Token-pasting users and generated register tables can fail to compile if a register, field, `__SHIFT`, or `_MASK` suffix is renamed.
- Shift/mask pairs must stay consistent. A wrong shift with a plausible mask, or vice versa, can silently program the wrong hardware bits.
- Repeated lane blocks invite copy/paste mistakes. `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` have similar field layouts but must keep their lane-numbered prefixes intact.
- Reserved fields are explicitly named and masked. Consumers should generally avoid writing nonzero values into reserved masks unless the hardware contract requires it.
- Chunk-local completeness checks need boundary awareness. The first visible register group is missing its opening shift definitions, and the final `RAWAONLANE2_DIG_RX_OVRD_OUT_2` group is missing the remaining shifts and all masks in this range.
- Numeric width conventions matter. These fields are mostly 16-bit register masks with `L` suffixes; normalizing them to shorter or wider forms could confuse generated comparisons or downstream scripts.
- Manual edits to generated headers are high risk because the authoritative source is likely an ASIC register database outside this repository slice.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_861388501669_0040` contains the beginning of `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_TX_PCS_IN`, including the first eight shift definitions for fields whose masks are visible here.
- Next chunk `chunk_31bf1e8c2341_0042` contains the remainder of `DPCSSYS_CR4_RAWAONLANE2_DIG_RX_OVRD_OUT_2`, including additional shift definitions and the masks for that register, and likely continues the rest of `RAWAONLANE2` plus later lane/register blocks.
- Register offsets for the macros in this chunk are not visible here; they must be resolved from the corresponding DPCS offset header/chunks.
- The runtime code paths that program DPCS CR4, RAWLANE3, and RAWAONLANE registers are outside this chunk, so actual sequencing constraints between reset, request, MPLL, adaptation, IRQ clear, and calibration fields remain unresolved.
- The generator/source database for DPCS 4.2.2 is not present in this chunk, so the reason for reserved bits, duplicated layouts, and ASIC-specific differences must be verified against generated-source provenance or adjacent accepted chunks.
