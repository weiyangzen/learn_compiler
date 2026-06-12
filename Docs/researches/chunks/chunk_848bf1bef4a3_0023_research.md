# Chunk Research: chunk_848bf1bef4a3_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 52444-54821

## Scope

This chunk is a generated AMD DPCS 4.2.0 register field mask header segment. It contains no executable C logic; its public surface is preprocessor macros that describe bit shifts and masks for hardware register fields. The range contains 2,114 `#define` macros: 1,057 `__SHIFT` macros and 1,057 `_MASK` macros, grouped under 264 register-name comments.

The chunk starts at `DPCSSYS_CR2_RAWCMN_DIG_AON_CMN_SRAM_BL_CFG` and ends at `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_PCS_OUT`. The included register groups cover:

- 9 common CR2 AON/common registers.
- 125 `RAWLANE0` register groups.
- 125 `RAWLANE1` register groups.
- The first 5 `RAWLANE2` TX PCS register groups.

## APIs And Data Definitions

The API exported by this chunk is macro-only. Each field follows the same convention:

- `DPCSSYS_CR2_<register>__<field>__SHIFT` gives the least-significant bit position.
- `DPCSSYS_CR2_<register>__<field>_MASK` gives the field mask, generally expressed as a 16-bit value with an `L` suffix.

Consumers are expected to combine these definitions with register address/offset macros from companion AMD ASIC register headers. Typical usage is read/modify/write against MMIO registers using the mask to clear or isolate a field and the shift to place or extract a value. This chunk does not define accessors, register addresses, enum values, reset values, or semantic constants for encoded field values.

Common CR2 AON/common register definitions in this range cover:

- SRAM built-in/self-test or boot-loader style configuration: `SRAM_PGATE_BL_EN`, `SRAM_BL_ROM`, `SRAM_BL_BYPASS`, `SRAM_BL_START`.
- Power-gating override inputs and outputs: PMA/PCS power stable/enables, reset override value/enable, power-gating mode override, monitor-valid override, monitor pull-down, and analog isolation override.
- Common supply and PLL override control: MPLLA/MPLLB force-enable and force-ack override values/enables, plus reference clock enable override.
- VREF and resistance handshakes/status: `VREF_CAL_DONE`, `RES_REQ`, `RES_ACK`, ASIC-side request/ack fields.
- Reference range override and MPLL power-down timing.

Lane 0 and lane 1 definitions are largely mirrored. Each lane exposes the same classes of fields:

- PCS transmit interface fields for override and live PCS input/output: reset/request handshakes, `PSTATE`, low-power detect (`LPD`), link `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state, detect-RX request/result, TX ACK, TX enable control, TX async/beacon/data controls, and TX-to-RX serial loopback controls.
- PCS receive interface fields for override and live PCS input/output: reset/request, adaptation request/continuous controls, CDR lock, signal detect, receiver valid, electrical idle, LFPS/loss-of-signal controls, VCO/ref load override values, RX rate/pstate/width, RX-to-TX serial loopback, and RX EQ controls.
- RX adaptation and equalization fields: FOM, TX pre/main/post direction requests, EQ delta IQ, EQ override, PH2 calibration, adaptation acknowledge, and continuous adaptation/off-cancel status.
- FSM monitor and fast-path calibration fields: override controls, memory/status monitor, startup calibration, RX adapt/AFE/DFE/bypass/reference/IQ calibration, TX common mode, TX RX detect, RX power-up, VCO wait/calibration, continuous calibration/adaptation phases, common calibration status, CR lock, DCC flags/status, OCLA, TX EQ update, RCAL status, and IQ phase offset.
- IRQ fields: per-condition IRQ status and clear registers, lane transceiver mode IRQ, RX PH2 calibration IRQs, RX-to-TX loopback IRQs, DCC on-demand IRQ, TX reset/request IRQs, and mask registers.
- PMA transfer fields: lane override inputs/outputs, supervisor PMA inputs, TX/RX PMA override outputs, MPHY override input/output, lane retune control, and RX adaptation override output.
- Lane-local TX/RX control fields: TX FSM and clock controls, DCC continuous status, TX/RX OCLA/UPCS OCLA, RX FSM control, RX LOS mask, RX data enable override, off-cancel/adapt continuous status.
- ATE-oriented PCS fields: ATE RX/TX override inputs, ATE TX override extension, master MPLL loop enable, ATE RX override extensions, and RX override output extension.

The lane 2 portion is partial in this chunk and only covers:

- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_OVRD_IN`
- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_OVRD_IN_1`
- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_PCS_IN`
- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_OVRD_OUT`
- `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_PCS_OUT`

## Control Flow

There is no runtime control flow in this chunk. The only structure is declarative: a comment names each register, followed by paired shift and mask macros for that register's fields.

Hardware control flow is implied by the register field names:

- Override registers generally pair a value bit or field with a matching override-enable bit. Software must set both consistently for the override to take effect.
- PCS/PMA handshake fields expose request/acknowledge paths such as `REQ`, `ACK`, `RESET`, `DETRX_REQ`, `DETRX_RESULT`, `RES_REQ`, and `RES_ACK`.
- IRQ status, clear, and mask registers imply the usual sequence of detecting a bit, optionally clearing it via a corresponding `_CLR` register, and controlling delivery through mask bits.
- Calibration/status fields expose FSM phase or completion state but do not implement polling or sequencing here.

Any actual sequencing, timing, retry behavior, or locking lives in source files that include this header.

## State

The macros describe hardware state surfaces, not C state. The visible state categories are:

- Common always-on/common state: SRAM boot/bypass/start controls, power-gating state/overrides, analog isolation, reference clock and MPLL force controls, VREF calibration status, resistance request/ack state, reference range selection, and MPLL power-down timing.
- Per-lane PCS TX/RX state: reset, request, acknowledge, link rate/width/pstate, low-power detect, PLL select/enable, master MPLL state, receiver detect, validity, signal detect, electrical idle, async/beacon/data enable, and serial loopback controls.
- Per-lane adaptation/calibration state: RX adaptation request/continuous state, FOM, EQ directions, PH2 calibration, VCO/ref load override, AFE/DFE/IQ/reference calibration phases, CR lock, RCAL and common calibration status.
- Per-lane interrupt state: individual IRQ status and clear bits plus mask bits.
- Per-lane PMA/MPHY state: lane power/reset/isolation-style overrides, TX/RX PMA outputs, supervisor inputs, MPHY override state, retune controls, and RX adaptation PMA outputs.
- Debug/observation state: OCLA, UPCS OCLA, FSM status monitor, TX DCC flags/status, TX EQ update, and IQ phase offset.

Most masks in this chunk occupy the low 16 bits and include explicit reserved fields such as `RESERVED_15_4`, `RESERVED_15_15`, or `RESERVED_15_2`. Those reserved masks are part of the exported generated interface, but consumers should not treat them as writable feature fields without hardware documentation.

## Dependencies

This header segment depends on standard C preprocessor behavior only. It has no local includes, functions, types, or compile-time expressions beyond literal integer masks and shifts.

Practical consumers depend on companion register address definitions and MMIO helpers elsewhere in the AMD DRM tree. The names in this chunk are field-level definitions; they are insufficient by themselves to locate a register. Correct use requires matching these masks to the corresponding DPCS 4.2.0 register offsets and to the relevant lane/common hardware block selected by higher-level driver code.

The `RAWLANE0` and `RAWLANE1` groups are structurally mirrored, so driver code may use per-lane tables or generated register-offset patterns outside this chunk. The lane 2 section begins here but is incomplete, so any lane-2-wide analysis must continue into the next chunk.

## Risks And Edge Cases

- The file appears generated. Manual edits risk breaking consistency between `__SHIFT` and `_MASK` pairs or diverging from the authoritative hardware register database.
- Many fields use value/enable override pairs. Setting only the value or only the enable bit may leave hardware under normal control or force an unintended state.
- Reserved bit masks are present. Read/modify/write users must preserve reserved bits according to hardware requirements and avoid blindly writing reserved masks as feature fields.
- Similar register names repeat across lanes and across PCS/PMA/FSM/IRQ domains. Copy/paste mistakes between `RAWLANE0`, `RAWLANE1`, and `RAWLANE2` macros would compile but target the wrong field names.
- Multi-bit fields such as `PSTATE`, `WIDTH`, `RATE`, `IBOOST_LVL`, VCO/ref load values, thresholds, and timing fields require callers to shift and range-check values correctly. The masks do not encode legal enum values.
- IRQ status and clear registers are split into separate macro groups. Confusing status bits with clear bits could miss interrupts or clear pending state unexpectedly.
- The chunk boundary ends in the middle of the lane-series expansion. Lane 2 has only TX PCS definitions here; RX, FSM, IRQ, PMA, TX/RX control, and ATE definitions are expected in following lines/chunks.

## Unresolved Cross-Chunk References

- Definitions before line 52444 likely contain earlier CR2 common/PMA/PLL or lane register groups needed to understand the full DPCS 4.2.0 mask namespace.
- Definitions after line 54821 are needed for the remainder of `RAWLANE2` and probably later lanes or common blocks.
- Register address/offset macros are not in this chunk; they must be resolved from companion ASIC register headers before these masks can be connected to actual MMIO addresses.
- Runtime users are not visible here. Cross-reference with AMD DRM DPCS/display PHY programming code is needed to identify which fields are actively used, which are debug-only, and which are generated but unused.
