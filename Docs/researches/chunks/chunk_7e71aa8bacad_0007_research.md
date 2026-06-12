# Chunk Research: chunk_7e71aa8bacad_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 14325-16701

## Scope

This chunk is a generated DPCS 4.2.0 register shift/mask header slice for `DPCSSYS_CR0_RAWLANE*` blocks. It contains 2,114 `#define` constants: 1,059 `_SHIFT` constants and 1,055 `_MASK` constants across 264 visible register-name prefixes.

There are no callable C functions, structs, or runtime branches in this range. The practical API is the macro namespace used by AMD display register helpers to bind hardware register fields into mask/shift tables. Register offsets are not defined here; these macros must be paired with DPCS offset headers and the generated register-access layer.

The line range starts in the middle of `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1` mask definitions and ends in the middle of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1` shift definitions. Complete per-register analysis for those two boundary registers requires adjacent chunks.

## APIs and Macro Families

### PCS XF lane control and status

The first and last portions of the chunk cover `DIG_PCS_XF` fields for raw lanes:

- Lane 0 tail macros define remaining ATE TX override input bits for beacon enable, lane TX-to-RX serial loopback, async TX data override, then complete `MASTER_MPLL_LOOP`, `ATE_RX_OVRD_IN_1`, `ATE_RX_OVRD_IN_2`, `ATE_RX_OVRD_IN_3`, `RX_OVRD_OUT_2`, and `TX_OVRD_IN_2`.
- Lane 1 and lane 2 each have a full repeated PCS block: TX override input, TX PCS input/output, RX override input, RX PCS input, RX override/status output, RX adapt acknowledgement/FOM, TX pre/main/post direction fields, lane number, reserved fields, ATE overrides, RX EQ overrides, TX/RX termination controls, and RX phase-2 calibration fields.
- Lane 3 starts the same repeated PCS block from `TX_OVRD_IN` through `RX_OVRD_IN_1`, but the chunk stops before that register's masks and before the rest of lane 3.

Important field groups include `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLL_EN`, `MPLLB_SEL`, master MPLL state/override bits, reset/request handshakes, DETRX request/result, TX/RX data enable overrides, serial and parallel loopback override bits, adaptation request/continuous controls, CDR load override fields, LOS threshold override fields, TX beacon and async data controls, `RX_VALID`, and RX equalization controls.

### PCS ATE and override plumbing

`DIG_PCS_XF_ATE_*` registers expose production/test override inputs for PCS and PMA-facing signals. These include RX/TX override value and enable pairs, AFE/DFE adaptation enables, RX/TX data enables, loopback enables, VCO/reference load overrides, low-frequency VCO overrides, electrical-idle and async controls, MPLL controls, and termination override support.

The repeated pattern is mostly value/enable pairs, for example `*_OVRD_VAL` plus `*_OVRD_EN`. Consumers must treat these as hardware override switches rather than ordinary status fields: setting an enable bit can force the corresponding lane signal away from normal firmware or link-training control.

### DIG FSM monitor and fast-state registers

For lane 1 and lane 2, the chunk defines `DIG_FSM_*` monitor and fast-control fields:

- `FSM_OVRD_CTL` selects override enable/mode and override state bits.
- `MEM_ADDR_MON` and `STATUS_MON` expose monitor address/status fields.
- `FAST_RX_*` registers cover startup calibration, RX adapt, AFE/DFE/bypass/reference-level/IQ calibration, AFE/DFE adaptation, supervisor, TX common mode, TX RX detect, RX power-up, VCO wait/calibration, common calibration MPLL status, and continuous calibration/adaptation/data/phase/AFE steps.
- `FAST_FLAGS`, `CR_LOCK`, `TX_DCC_FLAGS`, `TX_DCC_STATUS`, `TX_EQ_UPDATE_FLAG`, `CMNCAL_RCAL_STATUS`, and `RX_IQ_PHASE_OFFSET` expose FSM flags, clock-recovery lock, TX duty-cycle correction, TX equalization update, RC calibration, and RX IQ phase status.

These macros describe the state machine's control/status bit geometry only. They do not encode state enum names, legal transition order, or timing requirements.

### DIG IRQ control

Lane 1 and lane 2 each include a repeated `DIG_IRQ_CTL_*` block:

- Sticky/status style registers for reset-return request, RX reset/request/rate/P-state/adapt-request/adapt-disable, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request.
- Matching clear registers for most events, using `_IRQ_CLR` names.
- `IRQ_MASK` and `IRQ_MASK_2` fields for interrupt masking.

The header does not say whether clear bits are write-one-to-clear, self-clearing, or level-sensitive. That behavior must be taken from hardware documentation or existing DPCS IRQ handling code.

### PMA XF and lane analog interface

Lane 1 and lane 2 include `DIG_PMA_XF_*` macros for PCS-to-PMA interface state:

- Lane/supervisor override input and output registers.
- TX and RX PMA input/output fields, including power state, reset, width/rate, request/ack, data enable, common-mode, TX DCC, and RX adaptation-related outputs.
- MPHY override input/output and lane RTUNE control fields.
- Supervisor PMA input fields and RX adapt override output fields.

These fields bridge digital PCS control to PMA analog/PHY behavior. Misprogramming override enables or reset/request fields can affect link bring-up, calibration, and power sequencing.

### TX_CTL and RX_CTL helper blocks

Lane 1 and lane 2 contain smaller TX/RX control blocks:

- `DIG_TX_CTL_TX_FSM_CTL`, `TX_CLK_CTL`, `TX_DCC_CONT_STATUS`, `OCLA`, and `UPCS_OCLA` provide TX FSM override/status, TX clock control, TX DCC continuous status, and observation/control logic analyzer fields.
- `DIG_RX_CTL_RX_FSM_CTL`, `RX_LOS_MASK_CTL`, `RX_DATA_EN_OVRD_CTL`, `OFFCAN_CONT_STATUS`, `ADAPT_CONT_STATUS`, and `UPCS_OCLA` provide RX FSM controls, loss-of-signal mask control, RX data-enable override, continuous offset-cancel/adaptation status, and observation fields.

These are lane-local control and debug surfaces. The bit definitions are uniform between lanes 1 and 2 in this chunk.

## Control Flow

There is no executable control flow. The compile-time flow is:

1. The preprocessor exposes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants.
2. AMD display register macros such as `SF`/`LE_SF`-style helpers collect those constants into generated mask/shift structures.
3. Runtime code combines those masks/shifts with sibling offset definitions, then uses register access helpers to read, write, update, mask, or poll hardware fields.

The implicit hardware ordering in the chunk is lane-oriented. Lane 0 is a tail fragment, lanes 1 and 2 are complete repeated lane blocks, and lane 3 begins the next repeated block.

## State and Data Mutations

This header mutates no runtime state directly. It defines constants that allow other code to mutate or inspect DPCS hardware state.

Hardware state represented by these macros includes:

- PCS TX/RX lane request, reset, acknowledge, rate, width, P-state, low-power, data-enable, and valid-status state.
- MPLL selection, enable, master state override, and MPLL loopback controls.
- RX adaptation, AFE/DFE calibration, continuous adaptation, offset-cancel, loss-of-signal threshold, CDR VCO/reference load, and RX phase-2 calibration state.
- TX beacon, async data, DETRX request/result, TX common mode, TX DCC, and TX equalization update state.
- Serial and parallel loopback override controls.
- Lane-local FSM, IRQ, PMA interface, TX control, RX control, and debug/OCLA state.
- Reserved fields, which document occupied bit ranges but should not be programmed as functional fields.

## Dependencies

This chunk depends on the surrounding generated AMD register ecosystem:

- Sibling DPCS 4.2.0 offset headers define register addresses such as `ixDPCSSYS_CR0_RAWLANE*_...`; this file defines only bit geometry.
- AMD display register helper macros and generated mask/shift structures consume these names. Existing display code uses `LE_SF`/similar field helpers for DPCS raw-lane fields in link encoder code, illustrating the expected macro naming contract.
- Hardware semantics come from AMD's register database and programming guides, not from this header. Legal values for fields such as `PSTATE`, `WIDTH`, `RATE`, FSM state, IRQ masks, and calibration controls are not encoded here.
- Adjacent chunks provide missing boundary definitions for the lane 0 ATE TX override register before line 14325 and the rest of lane 3 after line 16701.
- Cross-generation DPCS headers reuse many of these names and layouts. Consumers may share code paths across DCN/DPCS generations, but this chunk only proves the DPCS 4.2.0 masks present in this file.

## Risks and Edge Cases

- The chunk starts and ends mid-register. A merger must avoid treating `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1` or `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1` as fully covered by this report alone.
- Repeated lane blocks are easy to mis-index. Lane 1 and lane 2 are complete in this range, while lane 0 and lane 3 are partial.
- Most registers are 16-bit-style masks stored as `L` long constants, commonly with reserved high-bit fields such as `0x00008000L` or `0x0000E000L`. Consumers should rely on existing unsigned register helpers and avoid signed narrowing assumptions.
- Override fields commonly come in value/enable pairs. Writing only the value bit without the enable bit, or enabling stale override values, can produce confusing hardware behavior.
- IRQ and clear registers expose status, mask, and clear fields but not their write semantics. Incorrect clear handling can drop or repeatedly retrigger lane events.
- FSM and calibration fields likely have sequencing and timing requirements. The masks do not protect code from forcing unsafe transitions.
- Reserved masks are present in many registers. Software should not repurpose or preserve reserved bits blindly unless the established register helper sequence does so intentionally.
- Manual edits to this generated header would be fragile because mask, shift, and offset headers must remain synchronized with the hardware register database.

## Unresolved Cross-Chunk References

- Lines before 14325 contain the shifts and early masks for `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`.
- Lines after 16701 contain the remaining shifts/masks for `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1` and the rest of lane 3's repeated PCS/FSM/IRQ/PMA/control blocks.
- Register offset definitions are outside this chunk and may be in sibling `dpcs_4_2_0_offset.h`-style headers.
- Legal enum values, reset defaults, access permissions, volatile behavior, polling requirements, and write-one-to-clear behavior are not visible in this mask file.
- The relationship between these raw lanes and higher-level link encoder lane mapping, PHY routing, DP/HDMI mode selection, and firmware-managed training is implemented outside this header.
- Any generation-specific differences between DPCS 4.2.0 and nearby DPCS/DCN versions require comparison with other generated headers or driver register tables outside this chunk.
