# Chunk Research: chunk_b3b04d3210e0_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 95941-98384

## Scope

This chunk is a data-only slice of the generated DCN 4.1.0 shift/mask header. It contains C preprocessor constants for DPCSSYS CR1 raw lane and always-on raw lane digital PHY register fields. There are no functions, structs, enums, include guards, executable statements, or runtime branches in this line range.

The chunk begins cleanly at `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_TXRX_TERM_CTRL_OVRD_IN`, after earlier RAWLANE2 PCS register definitions that are outside this range. It then covers the remainder of visible RAWLANE2 PCS/FSM/IRQ/PMA/TX_CTL/RX_CTL/ATE definitions, a full visible RAWLANE3 register sequence from PCS TX override through PCS/FSM/IRQ/PMA/TX_CTL/RX_CTL/ATE definitions, the RAWAONLANE0 always-on lane sequence, and the first six RAWAONLANE1 always-on lane registers. The range ends cleanly after `DPCSSYS_CR1_RAWAONLANE1_DIG_DFE_PHASE_EVEN_VDAC_OFST`; subsequent RAWAONLANE1 fields continue after the chunk.

## APIs And Data Defined

- The public surface is a generated macro API with names of the form `DPCSSYS_CR1_<LANE>_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR1_<LANE>_<REGISTER>__<FIELD>_MASK`.
- This range contains 2,130 `#define` directives grouped by 314 register comment headers. The definitions are balanced: 1,065 `__SHIFT` constants and 1,065 `_MASK` constants.
- Shift constants encode the field least-significant-bit position. Mask constants encode the field bit mask as `L`-suffixed hexadecimal literals, usually for 16-bit PHY register layouts.
- RAWLANE2 coverage in this chunk includes TX/RX termination control, RX equalization override, phase-2 calibration, FSM override/status/fast flags, IRQ latches and clears, PMA transfer controls, TX/RX control status, and ATE override fields.
- RAWLANE3 coverage repeats the same general RAWLANE pattern, but starts earlier: PCS TX/RX override and input/output fields, lane number and reserved registers, ATE override fields, RX equalization overrides, FSM fast/calibration/status fields, IRQ mask/latch/clear fields, PMA transfer controls, and TX/RX control status fields.
- RAWAONLANE0 coverage contains always-on lane calibration and status fields: AFE/CTLE/DFE offsets, RX adaptation figure-of-merit and tap values, phase-adjust data, MPLL coarse tune/status/disable controls, fast flags, adaptation controls, TX/RX override input, LOS and signal-detect controls, RX override outputs, calibration codes, DCC code banks, firmware configuration words, lane transceiver mode fields, and TX/RX DCC bypass controls.
- RAWAONLANE1 coverage at the end mirrors the start of RAWAONLANE0: AFE/CTLE offset, RX adaptation IQ/FOM, DFE summer odd offset, and DFE phase even offset.
- Common field patterns include `*_OVRD_VAL` plus `*_OVRD_EN`, one-bit interrupt/status flags plus corresponding `*_CLR` registers, full-width `DATA` or `ADDR` fields, and explicit `RESERVED_*` masks.

## Control Flow

There is no local control flow. The chunk supplies constants that are consumed by driver register-access helpers and generated register tables.

Typical consuming flow is indirect:

1. A DCN 4.1 source file includes the matching generated offset header and this shift/mask header.
2. A register macro or register table selects an address macro from an offset header and one or more field macros from this header.
3. Helper macros combine a field value with `__SHIFT` and `_MASK` constants to compose a masked MMIO update or extract a field from a register read.
4. The resulting read or write affects DPCSSYS CR1 PHY lane state during link bring-up, lane training, calibration, interrupt handling, diagnostics, or power/state transitions.

The `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MASK` definitions imply producer/consumer interrupt flow, but the actual sequencing and acknowledgement logic is outside this generated header.

## State And Data Effects

- This chunk declares immutable preprocessor constants only; it allocates no storage and mutates no C state.
- At runtime, consumers use these constants to access hardware state in DPCSSYS CR1 raw lane registers.
- RAWLANE2 and RAWLANE3 fields describe per-lane PCS/PMA/FSM/IRQ state, including TX/RX data enables, reset/request handshakes, RX adaptation requests, pstate and rate interrupts, loopback enables, termination controls, equalization overrides, VCO/reference load overrides, and calibration status.
- RAWAONLANE0 and RAWAONLANE1 fields describe always-on lane analog/calibration state, including AFE/CTLE/DFE offsets, slicer controls, RX signal detect calibration and filters, MPLL calibration status, firmware configuration words, DCC calibration codes, and lane transceiver mode.
- Reserved masks are part of the data contract. Consumers should avoid writing arbitrary values into reserved ranges unless following a generated sequence or documented hardware workaround.
- Override fields are stateful at hardware level. Correct use generally requires programming the override value and override-enable field coherently, then later restoring or clearing the override if normal PHY/FSM control should resume.

## Dependencies

- Direct DCN 4.1 code includes this exact header in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, together with `dcn/dcn_4_1_0_offset.h`, and uses generated `FD_MASK`/`FD_SHIFT` style macros to populate register field tables.
- The register addresses for these `DPCSSYS_CR1_*` field names are not in this chunk. Matching `ixDPCSSYS_CR1_*` offsets are visible in generated DPCS offset headers such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, `dpcs_4_2_2_offset.h`, and `dpcs_4_2_3_offset.h`.
- Consumers depend on exact macro spelling for token pasting. The lane instance portion, such as `RAWLANE2`, `RAWLANE3`, `RAWAONLANE0`, and `RAWAONLANE1`, is part of the ABI between generated headers and driver macros.
- Register access helper macros outside this chunk are responsible for applying the masks and shifts correctly. This header does not validate field width, legal values, reset defaults, or sequencing rules.
- The authoritative source is the generated AMD register database. Field semantics here are mostly inferable from names; detailed legal values and side effects require hardware documentation or generator metadata.

## Risks And Invariants

- Numeric fidelity is the key invariant. Any wrong bit position or mask can silently direct a valid MMIO write to the wrong PHY bit while still compiling.
- Every field in this chunk has both a shift and a mask definition. This range has clean macro boundaries at both ends, but it is not a complete source-file semantic unit because adjacent RAWLANE2 and RAWAONLANE1 register families are outside the range.
- Mask width must remain consistent with the field shift and expected field width. Examples include one-bit flags, multi-bit controls such as termination/equalization/tap values, and full-width `0xFFFFL` `DATA`/`ADDR` fields.
- Interrupt clear registers and mask registers are naming-compatible but semantically different from status registers. Accidentally using a `*_CLR` field in a read path, or a status field in a clear path, would compile but can produce incorrect interrupt behavior.
- RAWLANE2 and RAWLANE3 definitions are highly repetitive. Copy/paste or generator drift between lane instances is hard to detect by compilation alone and should be checked against offset and mask consistency.
- RAWAONLANE fields control low-level analog calibration and always-on PHY behavior. Incorrect override, calibration-code, MPLL, or DCC programming may affect link stability rather than producing an obvious software failure.
- Reserved masks occupy large portions of many 16-bit registers. Whole-register writes must preserve or intentionally set reserved bits according to the hardware contract.
- This is generated register metadata. Manual edits are high risk unless tied to a known register-map erratum and mirrored consistently across matching offset/mask files.

## Unresolved Cross-Chunk References

- Lines before 95941 contain earlier RAWLANE2 PCS definitions, including the immediately preceding `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_EQ_DELTA_IQ_OVRD_IN` group.
- Lines after 98384 continue RAWAONLANE1 with `DPCSSYS_CR1_RAWAONLANE1_DIG_DFE_PHASE_ODD_VDAC_OFST`, further DFE/reference/phase-adjust/adaptation fields, and the rest of the RAWAONLANE1 always-on lane sequence.
- Register offsets for all fields are outside this chunk and must be resolved through generated DPCS/DCN offset headers.
- Runtime users that initialize, poll, mask, clear, or override these fields are outside this header. This chunk does not show which fields are safe to write together or which status bits require polling.
- Legal values, reset defaults, timing units, calibration ordering, and side effects for fields such as `FAST_FLAGS`, `FSM_*`, `IRQ_CTL_*`, `MPLL_*`, `DCC_*`, and `RX_SIGDET_*` are not documented in this slice.
