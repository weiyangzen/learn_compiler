# Chunk Research: chunk_6adc2defb071_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 110076-112571

## Scope

This chunk is a generated AMD DCN 3.2.0 ASIC register shift/mask header slice. It exports preprocessor constants only: no functions, structs, runtime branches, or storage definitions appear in this range. The constants describe 16-bit field layouts for C20 PHY CR1 RAWLANE3 digital RX/FSM registers, RAWLANEAON0 digital TX/RX always-on lane registers, and the beginning of RAWLANEAON1 digital TX always-on register masks.

The range begins mid-register in `C20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_IRQ_MASK`: line 110076 starts at `RX_RATE_IRQ_MSK__SHIFT`, while the corresponding `RX_REQ_IRQ_MSK__SHIFT` and register comment are before this chunk. The range ends at `C20_PHY_CR1_RAWLANEAON1_DIG_TX_MPLLA_CAL_DONE_BANK_3`, with later RAWLANEAON1 TX/RX calibration fields expected in a following chunk.

## APIs And Exports

The public surface is a large set of `#define` names following the local generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted bit mask, usually with an `L` suffix.
- `//<REGISTER>` comments group field constants by hardware register.

Major exported register groups in this chunk:

- `C20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_*`: RX IRQ mask, enable, status, and clear fields for reset, request, rate, pstate, adapt request/disable, term control, and RX margin events.
- `C20_PHY_CR1_RAWLANE3_DIG_RX_CTL_*`: RX control/status fields for termination code, offcan/adapt status, adapt mode/select, PPM drift, CDR detector state, PMA misc control, FOM/reference-error/IQ/phase-adjust/margin data, FSM IRQ enables, rate IRQ ack, and IQ/phase-adjust read/write/update fields.
- `C20_PHY_CR1_RAWLANE3_DIG_RX_PMA_XF_*`: RX/PMA handshake and override fields for request/reset/ack.
- `C20_PHY_CR1_RAWLANE3_DIG_FSM_*`: FSM override, jump bank, mask auto-reset, breakpoints, memory address monitor, status monitor, firmware config stage, scratch registers 0-11, CR locks, fast-path flags, and many skip flags for TX/RX calibration/adaptation steps.
- `C20_PHY_CR1_RAWLANEAON0_DIG_TX_*`: always-on lane 0 TX firmware states, memory breakpoint, SRAM recovery controls/counters/addresses, CCA counters, startup/continuous algorithm controls, fast flags, high-power-protection and lane-transceiver inputs/overrides, TX disable/init status, MPLLA/MPLLB DCC range/full/half bank values, PLL calibration done bits, aggregate calibration done bits, DCC code fields, calibration bank select, and TX input.
- `C20_PHY_CR1_RAWLANEAON0_DIG_RX_*`: always-on lane 0 RX startup calibration skip controls, startup adaptation skip controls, continuous algorithm skip controls, fast flags, analog offset/calibration data, DCC and IQ calibration banks, DCC code readbacks, adaptation result banks, DFE tap offset valid/data fields, TX-equivalent adaptation thresholds, adaptation control words, CDR detector/recovery controls, RX override/sigdet/PMA/in/out fields.
- `C20_PHY_CR1_RAWLANEAON1_DIG_TX_*`: always-on lane 1 TX firmware states, SRAM recovery, TX algorithm controls, fast flags, HP protection/lane mode/disable controls, MPLLA/MPLLB DCC bank fields, and MPLLA calibration done bank 0-3 fields.

## Control Flow

There is no executable control flow. The only implied flow is hardware-protocol flow encoded as bit fields:

- IRQ fields are split into mask, enable, single-bit status, and single-bit clear registers. Driver code outside this header is expected to compose register writes by shifting values with `__SHIFT` and masking with `_MASK`.
- FSM override fields (`FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, `FSM_OVRD_EN`) imply an external sequence: choose an address/bank, enable override/jump, then start a command and monitor readiness/status bits.
- Calibration controls are encoded as skip/fast flags and calibration-done status bits. External code or firmware can bypass selected calibration phases, enable fast paths, then poll done flags or banked result fields.
- Banked DCC/IQ/adaptation groups repeat the same layouts for banks 0-3; external logic chooses a bank through `*_CAL_BANK_SEL` or lane/firmware state and then reads/writes the matching bank registers.

## State Encoded

All state is hardware state represented by register fields; this header stores none of it itself.

- IRQ state: RX request/rate/pstate/adaptation/reset/termination/margin interrupt masks, enables, latched status bits, and clear strobes.
- RX lane state: termination code, continuous offcan/adaptation enable status, adaptation mode and override enable bits, PPM drift plus valid bit, CDR detector state, margin status/error/delta values, and PMA handshake inputs/outputs.
- FSM/debug state: command-ready/status flags, ALU and wait-count flags, memory address monitor, breakpoints, firmware scratch words, config-stage completion bits, and CR register/memory locks.
- Calibration policy state: numerous `FAST_*` and `SKIP_*` one-bit flags controlling TX/RX startup, rate, continuous, DCC, DFE, AFE, IQ, VGA, CTLE, phase, signal-detect, and margining routines.
- Calibration result state: MPLLA/MPLLB TX DCC full/half range and common/differential values; RX VGEN, sigdet, reference, DFE, AFE, DCC, IQ, and adaptation result values; per-bank calibration done flags.
- Override state: TX/RX disable, lane transceiver mode, high-power protection, PMA request/reset/ack, RX signal-detect mask/filter, and output override fields.

Most registers are 16-bit layouts. Common masks are `0x0001L` for single-bit flags, `0x00FFL`/`0xFF00L` for low/high byte values, `0x000FL`/`0x00F0L` for nibble range fields, and full-word `0xFFFFL` value fields for scratch/address/counter registers.

## Dependencies And Integration

This chunk depends on the rest of `dcn_3_2_0_sh_mask.h` for adjacent register definitions and on companion address headers for the actual register offsets. It is normally consumed by AMDGPU/DCN register access helpers that combine address macros with these shift/mask constants.

The naming ties these constants to hardware blocks rather than C symbols:

- `C20_PHY_CR1_RAWLANE3` constants are lane-3 PHY CR1 raw-lane RX/FSM definitions.
- `C20_PHY_CR1_RAWLANEAON0` constants are always-on lane 0 TX/RX definitions.
- `C20_PHY_CR1_RAWLANEAON1` constants begin the same always-on lane 1 TX pattern.

The generated values must match the ASIC register specification exactly. Downstream code will likely use helper macros such as field set/get wrappers elsewhere in the driver tree; those wrappers rely on these constants being consistent pairs.

## Risks

- Manual edits are high risk: a wrong shift or mask silently programs the wrong hardware bit and can break link training, RX adaptation, calibration, interrupt handling, or power-up sequencing.
- The chunk starts and ends inside larger repeated generated sections. Reviewing this chunk alone cannot prove that the first `IRQ_MASK` group or the RAWLANEAON1 lane-1 groups are complete.
- Many fields are one-bit skip/fast controls with similar names. Copy/paste errors between startup/rate/continuous, TX/RX, or lane0/lane1 groups would be hard to detect by compilation.
- Reserved masks are part of the generated contract. Code writing whole registers must preserve reserved bits or use these masks carefully.
- Lane/bank repetition creates consistency expectations across RAWLANE3, RAWLANEAON0, RAWLANEAON1, and banks 0-3. A mismatch may indicate generator input drift rather than a local logic bug.

## Unresolved Cross-Chunk References

- The `C20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_IRQ_MASK` register group begins before line 110076; this chunk lacks the register comment and at least the `RX_REQ_IRQ_MSK__SHIFT` definition.
- Register address definitions for all groups are outside this `*_sh_mask.h` chunk, likely in a paired `dcn_3_2_0_offset.h` or surrounding include file.
- Earlier chunks likely define equivalent RAWLANE0/1/2 or prior RAWLANE3 TX/RX fields needed to validate repeated lane consistency.
- Later chunks should continue RAWLANEAON1 after `DIG_TX_MPLLA_CAL_DONE_BANK_3`, likely including MPLLB/TX aggregate calibration done, TX code fields, and RAWLANEAON1 RX calibration/adaptation fields.
- Consumers that interpret the semantic meaning of fields such as `SKIP_RX_*`, `FAST_RX_*`, `RX_ADPT_*`, and `*_CAL_DONE` are outside this header and must be checked in driver logic or firmware programming code.
