# Chunk Research: chunk_ab31d2353150_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 73571-76037

## Scope

This chunk is a generated-style slice of the DCN 3.2.0 shift/mask register header. It contains only preprocessor constants for hardware register bitfields plus comment labels for register groups. There are no functions, structs, enums, variables, include directives, conditionals, or executable C statements in this range.

The visible API surface is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` defines the starting bit position of a field.
- `<REGISTER>__<FIELD>_MASK` defines the already-positioned mask for that field.

The range contains 2,097 `#define` lines: 1,052 shift macros and 1,045 mask macros. The imbalance comes from chunk boundaries: the first visible lines are inside a `RAWLANE1` RX IRQ enable-flags register, while the final visible lines are inside a `RAWLANE3` TX PCS override register.

## APIs And Data Defined

Major macro families visible in this chunk:

- `C20_PHY_CR0_RAWLANE1_DIG_RX_IRQ_CTL_*`: tail of RX IRQ enable flags plus per-event RX IRQ status and clear registers for reset, request, rate, P-state, adapt request/disable, termination control, and margining events. Most single-event registers expose bit 0 as the event or clear bit and reserve bits 15:1.
- `C20_PHY_CR0_RAWLANE1_DIG_RX_CTL_*`: RX control/status fields for termination code, off-cancel/adapt continuous status, adapt mode selection, PPM drift and valid status, CDR detect state, PMA miscellaneous controls, adaptation mode enables, adaptation figures of merit, reference error, IQ adjustment, phase-adjust linear/map controls and update strobes, margin deltas/status/errors, FSM control, rate IRQ acknowledgement, IQ code read/write, and phase-adjust update enable.
- `C20_PHY_CR0_RAWLANE1_DIG_RX_PMA_XF_*`: RX PMA cross-interface override/input fields for reset, request, rate, P-state, acknowledge, and related override-enable bits.
- `C20_PHY_CR0_RAWLANE1_DIG_FSM_*`: firmware/FSM control and observability fields, including FSM override control, jump bank, control register, memory breakpoints, memory address monitor, status monitor, firmware config stage, scratch registers 0-11, CR lock, fast-path controls, skip-calibration controls, and RX calibration status.
- `C20_PHY_CR0_RAWLANE2_DIG_TX_PCS_XF_*`: lane-level TX PCS inputs, override inputs, actual inputs, override outputs, outputs, and context config fields. These cover loopback controls, lane link number, reset/request/P-state/LPD/data/invert/clock/beacon/MPLL fields, master MPLL state, deskew, recalibration, context selection, TX voltage/equalization presets, and context-coded override metadata.
- `C20_PHY_CR0_RAWLANE2_DIG_TX_FW_XF_*`: TX firmware interface overrides, inputs, outputs, lane number, and acknowledgement/status-style fields for reset, request, rate, P-state, LPD, data enable, invert, clock ready, beacon, MPLL, TX equalization values, and calibration/recalibration controls.
- `C20_PHY_CR0_RAWLANE2_DIG_TX_IRQ_CTL_*`: TX IRQ mask, enable, status, and clear fields for reset, request, rate, RX-to-TX parallel loopback enable/disable, RTUNE, TX termination control, and lane transceiver mode events.
- `C20_PHY_CR0_RAWLANE2_DIG_TX_CTL_*`: TX control/status fields for FSM control, clock control, off-cancel continuous status, rate IRQ acknowledgement, termination code, firmware power-up done, and MPLLA/MPLLB restore calibration controls.
- `C20_PHY_CR0_RAWLANE2_DIG_TX_PMA_XF_*`: TX PMA lane, support, input/output, and RTUNE fields bridging the digital TX control layer to PMA-facing hardware.
- `C20_PHY_CR0_RAWLANE2_DIG_RX_PCS_XF_*`: RX PCS override inputs, inputs, override outputs, outputs, and context config registers. These describe reset/request/P-state/adaptation/mode/data/valid/ack/DFE/FFE/CTLE/signal-detect/context fields and context-coded adaptation/equalization configuration.
- `C20_PHY_CR0_RAWLANE2_DIG_RX_FW_XF_*`: RX firmware interface override/input/output fields for reset/request/rate/P-state/adapt controls, data enable, clock ready, adaptation acknowledgement/FOM, TX pre/main/post directions, and clock-control settings.
- `C20_PHY_CR0_RAWLANE2_DIG_RX_IRQ_CTL_*`: RX IRQ mask, enable, status, and clear registers corresponding to the RAWLANE1 RX IRQ schema.
- `C20_PHY_CR0_RAWLANE2_DIG_RX_CTL_*`: RX control/status fields corresponding closely to the RAWLANE1 RX control schema.
- `C20_PHY_CR0_RAWLANE2_DIG_RX_PMA_XF_*`: RX PMA cross-interface override/input fields corresponding closely to the RAWLANE1 RX PMA schema.
- `C20_PHY_CR0_RAWLANE2_DIG_FSM_*`: RAWLANE2 FSM control, firmware scratch/status, fast-path, skip-calibration, and RX calibration-status fields corresponding closely to the RAWLANE1 FSM schema.
- `C20_PHY_CR0_RAWLANE3_DIG_TX_PCS_XF_*`: beginning of RAWLANE3 TX PCS lane and override input fields. This chunk includes lane override/input registers and the start of `TX_PCS_XF_OVRD_IN_2`.

## Control Flow

There is no runtime control flow. The preprocessor content in this range is also unconditional: no `#if`, `#ifdef`, `#else`, `#endif`, `#include`, or `#undef` appears inside the requested lines.

The only ordering is the generated hardware register-map ordering. Register comment labels are followed by their shift definitions and then their mask definitions. Consumer code supplies behavior by pairing these macros with matching DCN 3.2.0 register offset macros and AMD display register helpers such as field set/get/update helpers.

## State And Data Effects

This chunk has no direct state effects. It does not access MMIO, allocate memory, lock, poll, or mutate driver data.

The macros indirectly define how AMDGPU display code reads and writes C20 PHY RAWLANE registers:

- IRQ mask, enable, status, and clear fields gate or acknowledge hardware events for TX and RX lane control.
- PCS/FW/PMA cross-interface fields describe override paths and live signal paths between digital control logic, firmware-facing handshakes, PCS, and PMA.
- RX control fields expose adaptation state, margining, IQ and phase adjustment, CDR status, termination code, and rate-change acknowledgement.
- TX control fields expose FSM control, clock control, termination code, firmware power-up completion, and restore calibration controls.
- FSM fields expose firmware control, debug monitors, scratch registers, fast paths, and skip bits that can alter calibration sequencing.

Because these are bit positions and masks, incorrect values would usually compile successfully while causing silent hardware misprogramming at runtime.

## Dependencies

Visible and inferred dependencies:

- Matching register offset/address macros for the same `C20_PHY_CR0_RAWLANE*` register names are outside this chunk, typically in the corresponding DCN 3.2.0 offset header.
- Runtime use depends on AMDGPU/DC register access helper macros that combine register offsets with `*_MASK` and `*__SHIFT` constants.
- Semantic correctness depends on the external AMD hardware register database or generator that produced this header. This slice does not contain enough information to validate bit assignments against silicon documentation.
- The macro namespace is global after inclusion. It assumes translation units do not include incompatible ASIC shift/mask headers that define conflicting register field names.
- RAWLANE1, RAWLANE2, and RAWLANE3 blocks are mechanically repeated instance schemas. Consumer code must select the matching lane instance and corresponding offset table; this header does not provide an indexed abstraction.

## Risks And Invariants

- Boundary risk: the chunk starts at line 73571 inside `C20_PHY_CR0_RAWLANE1_DIG_RX_IRQ_CTL_IRQ_EN_FLAGS`. The register comment and earlier enable-flag shifts for RX request, rate, block acknowledgement, termination control, and global margin IRQ are before this range.
- Boundary risk: the chunk ends at line 76037 inside `C20_PHY_CR0_RAWLANE3_DIG_TX_PCS_XF_OVRD_IN_2`. The remaining masks for this register and later RAWLANE3 register groups are outside this range.
- Shift/mask pairs must remain synchronized. A correct macro name with a wrong bit position or mask would corrupt the intended field without necessarily causing a compiler error.
- Many status/clear/ack-like registers are one-bit fields by name, especially IRQ clear and rate-ack fields. Consumer code must preserve hardware-specific write-one-to-clear or acknowledgement semantics; this header only names bit locations.
- Override fields commonly appear as value plus `*_OVRD_EN` pairs. Setting an override value without its enable bit, or enabling an override with a stale value, can leave hardware in an unintended lane-control state.
- Calibration and skip-control fields in the `DIG_FSM_*` blocks can bypass RX/TX DCC, DFE, IQ, VGA, CTLE, ATT, margining, VCO, and startup/continuous calibration steps. Misuse can affect link training and lane stability.
- Repeated RAWLANE schemas are high risk for mechanical edits. RAWLANE1 and RAWLANE2 RX IRQ/RX CTL/FSM sections are near-duplicates with only the lane index changed; accidental divergence is hard to detect by inspection.
- Several fields occupy reserved high bits. Consumers should use the named masks instead of assuming contiguous low-bit fields.
- Integer suffixes are mostly `L`, including masks that reach high bits. Consumer code should use appropriate unsigned register-width types when combining masks.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier register families, and the beginning of the RAWLANE1 RX IRQ enable-flags group are outside this chunk.
- The matching register offset definitions for these shift/mask names are outside this file slice.
- The start of RAWLANE1 TX/RX PCS/FW/PMA definitions precedes this line range, so this chunk does not reconstruct the full RAWLANE1 lane map.
- The continuation of RAWLANE3 `TX_PCS_XF_OVRD_IN_2` and subsequent RAWLANE3 TX/RX/FSM groups follows this line range.
- Runtime sequencing rules for IRQ handling, firmware handshakes, overrides, calibration skip/fast modes, margining, and PMA/PCS programming are defined by consumer C code or hardware documentation, not by this header chunk.
