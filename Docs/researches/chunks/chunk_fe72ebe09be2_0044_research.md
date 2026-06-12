# Chunk Research: chunk_fe72ebe09be2_0044

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 104952-107542

## Scope

This chunk is a generated-style C preprocessor register-field definition segment. It contains only `#define` macros for `__SHIFT` constants, plus comment lines naming the register to which each field belongs. There are no functions, structs, enums, or executable statements in this range.

The chunk starts inside `C20_PHY_CR0_LANE3_DIG_ASIC_TX_ASIC_IN_0` at the `REQ` field and ends inside `C20_PHY_CR0_RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1` after `PSTATE_OVRD_EN`. The source range therefore has both an incomplete opening register group and an incomplete closing register group.

## APIs And Macro Surface

The exposed API is the preprocessor naming contract:

`C20_PHY_CR0_<block>__<field>__SHIFT`

Each macro value is a hexadecimal bit position within a 16-bit register field layout. Consumers are expected to use these shift constants together with corresponding mask constants and register address/offset definitions elsewhere in the AMD DPCS ASIC register headers.

Major macro groups visible in this chunk:

- `C20_PHY_CR0_LANE3_DIG_ASIC_TX_*`: Lane3 TX ASIC interface fields for request/low-power/pstate/rate/width, TX cursor settings, RX detect, acknowledge, calibration status, and TX miscellaneous override.
- `C20_PHY_CR0_LANE3_DIG_TX_*`: Lane3 TX power-state, power-up timing, DCC, statistics, clock alignment, LBERT, level-calculation, FIFO, and TX analog crossbar override/status fields.
- `C20_PHY_CR0_LANE3_DIG_ASIC_RX_*`: Lane3 RX ASIC override/input/output fields for reset, invert, data enable, request, pstate, rate, width, DFE bypass, VCO, signal detect, EQ/DFE taps, CDR, valid/ack status, and RX miscellaneous override.
- `C20_PHY_CR0_LANE3_DIG_RX_*`: Lane3 RX power control, VCO calibration, CDR/DPLL, adaptation controller, statistics, IQC, and RX analog crossbar fields.
- `C20_PHY_CR0_RAWLANE0_DIG_TX_*`: Rawlane0 TX PCS/FW/PMA interface, lane context configuration, request/ack handshakes, interrupt mask/enable/status/clear fields, TX FSM control, termination, and MPLL calibration controls.
- `C20_PHY_CR0_RAWLANE0_DIG_RX_*`: Rawlane0 RX PCS/FW/PMA interface, context configuration, request/ack/adaptation/margining controls, interrupt mask/enable/status/clear fields, RX control/status/FOM/margin/phase-adjust fields.
- `C20_PHY_CR0_RAWLANE0_DIG_FSM_*`: Rawlane0 firmware/FSM override, status, scratch/debug registers, lock bits, fast-mode flags, skip-calibration flags, and RX calibration status.
- `C20_PHY_CR0_RAWLANE1_DIG_TX_*`: Beginning of the Rawlane1 TX PCS/FW interface and context configuration, mirroring the Rawlane0 TX PCS/FW naming pattern until the chunk boundary.

## Control Flow Encoded By Fields

There is no C control flow, but many field names encode hardware control flow:

- Request/acknowledge handshakes appear repeatedly as `REQ`, `ACK`, `RESET`, `PSTATE`, and `*_OVRD_EN` pairs across ASIC, PCS, FW, and PMA interfaces.
- TX and RX power sequencing is represented by per-state power bits (`P0`, `P0S`, `P1`, `P2`) and timing fields such as `TX_REFGEN_EN_TIME`, `TX_CLK_EN_TIME`, `RX_VREG_EN_TIME`, `RX_CDR_EN_TIME`, and fast-path bypass flags.
- Calibration and adaptation flows are represented through DCC, VCO, IQC, CTLE/VGA/ATT/DFE, SSM, and FSM skip/fast controls. Status fields expose FSM state, done bits, calibration results, and counter outcomes.
- Interrupt control follows the common mask/enable/status/clear pattern, especially in Rawlane0 TX/RX IRQ groups. These fields imply that drivers or firmware must clear latched interrupt bits through matching `*_IRQ_CLR` registers.
- PCS/FW/PMA interfaces use context and override fields to steer lane rate, width, pstate, MPLL selection, loopback, recalibration, termination, DCC behavior, RX margining, and adaptation.

## State Represented

The chunk models PHY lane state at several layers:

- Lane3 TX state: ASIC input/output, TX power states, TX analog controls, DCC calibration state, TX statistic counters, clock alignment, LBERT pattern generation, FIFO bypass, TX termination, and TX equalization/cursor override state.
- Lane3 RX state: ASIC override and status, RX power states, RX VCO calibration, CDR/DPLL tuning, equalizer/adaptation state, RX statistic/match counters, IQ calibration, RX signal-detect calibration, AFE/slicer/IQ controls, loopback, termination, and analog status.
- Rawlane0 state: PCS/FW/PMA TX and RX handshakes, lane context configuration, interrupt state, adaptation/margining state, PMA request/ack state, FSM execution/debug/lock state, and many calibration policy flags.
- Rawlane1 state: initial TX PCS/FW state only; this chunk does not include the complete Rawlane1 TX block.

Most registers appear to be 16-bit layouts, with fields ending at `RESERVED_15_*` or full-width `VAL`/counter fields. Reserved fields are explicitly named and should be treated as nonsemantic padding unless later documentation says otherwise.

## Dependencies

Visible direct dependencies are only the C preprocessor and inclusion by other C/C header files. The macros are not useful alone; consumers need:

- The matching mask macros for the same register fields, likely in another part of this same `*_sh_mask.h` generated header.
- Register address or offset definitions for the same `C20_PHY_CR0_*` register names, likely in a paired ASIC register offset header.
- Read/modify/write helpers in AMD DRM DPCS/PHY code that combine masks, shifts, and register offsets.
- Hardware/firmware sequencing knowledge for when override-enable, self-clear, interrupt-clear, fast, and skip bits may be written.

## Risks And Sharp Edges

- The range starts and ends mid-register group. A reader using only this chunk will miss the first fields of `LANE3_DIG_ASIC_TX_ASIC_IN_0` and the remaining fields of `RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1`.
- All symbols are untyped preprocessor macros. Name typos or copy/paste between Lane3, Rawlane0, and Rawlane1 can compile if another macro exists but target the wrong field.
- The repeated override pattern separates override value from override enable. Setting a value field without the matching `*_OVRD_EN`, or leaving an override enabled after temporary use, can produce confusing hardware state.
- Many fields are self-clear, status, or clear-on-write style by naming (`*_CLR`, `*_SELF_CLEAR_DISABLE`, `*_DONE`, `*_IRQ`). Generic read/modify/write helpers must preserve semantics and avoid writing unintended one-shot bits.
- Reserved fields are defined with shifts, but writing them is risky. Generated headers expose them mechanically; driver code should not treat them as supported controls.
- The chunk contains a likely naming anomaly in `C20_PHY_CR0_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN__SHIFT`, where the register name is `P2` but the field token says `RX_P0_ANA_BLEEDER_EN`. This may be a generator/source naming defect or hardware naming carryover and should be verified against neighboring mask definitions or hardware docs before use.
- Large repeated blocks for Rawlane0 and Rawlane1 imply generated symmetry. Manual edits to one lane's fields would be high risk unless all replicated lane blocks are checked.

## Unresolved Cross-Chunk References

- Lines before 104952 are required to complete `C20_PHY_CR0_LANE3_DIG_ASIC_TX_ASIC_IN_0`; this chunk starts after `CLK_RDY`, `RESET`, `INVERT`, and `DATA_EN`.
- Lines after 107542 are required to complete `C20_PHY_CR0_RAWLANE1_DIG_TX_FW_XF_OVRD_IN_1` and the rest of Rawlane1 TX/RX/FSM register coverage.
- The corresponding `__MASK` definitions for these `__SHIFT` macros are outside this visible chunk, either earlier/later in the same oversized header or in a generated companion section.
- Register offset/address definitions, access helpers, and actual call sites are outside this chunk, so this report cannot confirm which fields are actively used by the Linux AMDGPU driver.
