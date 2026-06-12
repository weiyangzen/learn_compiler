# Chunk Research: chunk_c1d71a3c304b_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 74208-76622

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask register header. It contains preprocessor constants for `DPCSSYS_CR0_RAWLANE*` hardware register bitfields plus comment labels for register groups. There are no functions, structs, enums, variables, include directives, conditionals, or executable C statements in this range.

The visible API surface is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` gives a field start bit.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask.

The range contains 2,149 `#define` lines: 1,073 shift macros and 1,076 mask macros. The imbalance is caused by chunk boundaries: the range starts inside the mask half of a `RAWLANE0` ATE TX override register and ends inside the shift half of a `RAWLANE3` RX PCS input register.

## APIs And Data Defined

Major macro families visible in this chunk:

- `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_*`: tail of lane 0 PCS/ATE definitions, including ATE TX override masks, master MPLL loop enable fields, ATE RX override fields for LOS LFPS, LOS threshold, adapt/off-cancel continuous controls, VCO/reference load overrides, RX valid override output, and TX data/async/serial-loopback override inputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_PCS_XF_*`: full lane 1 PCS cross-interface block. It covers TX and RX override inputs, live PCS inputs/outputs, ACK/valid/FOM fields, RX TXPRE/TXMAIN/TXPOST direction fields, lane number, reserved registers, ATE overrides, RX equalization and phase-2 calibration controls, TX/RX termination controls, master MPLL loop fields, RX valid override output, and secondary TX override inputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_FSM_*`: lane 1 FSM/debug/calibration control fields. These include FSM jump/override/break controls, memory address and status monitors, fast RX/TX calibration shortcuts, continuous calibration/adaptation fast controls, fast flags, CR register/memory locks, TX DCC flags/status, OCLA controls, TX equalization update flag, common calibration RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_*`: lane 1 IRQ status, clear, and mask fields for RX reset/request/rate/P-state/adapt events, lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback enable, DCC on-demand, TX reset, and TX request. Most single-event status/clear registers expose bit 0 plus reserved high bits; `IRQ_MASK` has multiple mask fields in one register.
- `DPCSSYS_CR0_RAWLANE1_DIG_PMA_XF_*`: lane 1 PMA cross-interface override/input/output fields for lane power/reset/request/rate/P-state/width, support controls, TX PMA signals, RX PMA signals, RTUNE, MPHY overrides, and RX adaptation PMA outputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_TX_CTL_*` and `DPCSSYS_CR0_RAWLANE1_DIG_RX_CTL_*`: lane 1 control/status registers for TX FSM, TX clock, TX DCC continuous status, TX/RX OCLA, RX FSM enable/rate-change behavior, LOS mask count, RX data-enable override timing, off-cancel/adapt continuous status, and UPCS observation.
- `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_*`, `DPCSSYS_CR0_RAWLANE2_DIG_FSM_*`, `DPCSSYS_CR0_RAWLANE2_DIG_IRQ_CTL_*`, `DPCSSYS_CR0_RAWLANE2_DIG_PMA_XF_*`, `DPCSSYS_CR0_RAWLANE2_DIG_TX_CTL_*`, and `DPCSSYS_CR0_RAWLANE2_DIG_RX_CTL_*`: lane 2 repeats the same broad schema as lane 1, with the lane index changed. The visible register groups cover complete PCS, FSM, IRQ, PMA, TX control, RX control, ATE, MPLL loop, and secondary override definitions for lane 2.
- `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_*`: beginning of lane 3 PCS definitions. This chunk includes TX override/input/output, RX override inputs, VCO/reference load RX overrides, and the start of `RX_PCS_IN`; the remainder of lane 3 is outside the requested range.

## Control Flow

There is no runtime control flow. The preprocessor content in this range is unconditional: no `#if`, `#ifdef`, `#else`, `#endif`, `#include`, or `#undef` appears inside the requested lines.

The only ordering is generated register-map ordering. Each register comment is followed by shift definitions and then mask definitions. Consumer code supplies behavior by combining these macros with matching DCN 4.1.0 register offset macros and AMD display register read/modify/write helpers.

## State And Data Effects

This chunk has no direct state effects. It does not perform MMIO, allocate memory, lock, poll, or mutate driver-owned data.

The macros indirectly define how AMDGPU display code can read or write DPCSSYS CR0 raw-lane registers:

- PCS and PMA cross-interface fields describe override paths and live signal paths for TX/RX reset, request, P-state, LPD, width, rate, data enable, async data, valid, clock, ACK, and loopback signals.
- ATE fields provide manufacturing/test override values and enable bits for RX/TX reset/request, adaptation, data enable, LOS threshold/LFPS, VCO/reference load, TX beacon, TX boost, and term/equalization controls.
- IRQ status/clear/mask fields define the bit layout for handling lane events and acknowledging lane state changes.
- FSM fields expose calibration/debug controls that can force jumps, inspect state, lock control-register/memory access, or accelerate/bypass parts of RX/TX calibration sequencing.
- TX/RX control fields define enable, timing, observation, and status bit locations used by higher-level lane bring-up and link-management code.

Incorrect shift/mask values would generally compile cleanly but cause hardware register writes to touch the wrong bits at runtime.

## Dependencies

Visible and inferred dependencies:

- Matching register offset/address macros for the same `DPCSSYS_CR0_RAWLANE*` register names are outside this chunk, typically in the corresponding DCN 4.1.0 offset header.
- Runtime users depend on AMDGPU/DC register helper macros that pair `*_MASK` and `*__SHIFT` constants with MMIO offsets.
- Semantic correctness depends on the external AMD hardware register database or generator that produced this header. This slice cannot independently validate silicon bit assignments.
- The macro namespace is global after inclusion. It assumes translation units do not include incompatible ASIC shift/mask headers with colliding register field macro names.
- RAWLANE1 and RAWLANE2 are mechanically repeated instance schemas; consumer code must select the matching lane instance and offset table because this header does not provide an indexed abstraction.

## Risks And Invariants

- Boundary risk: the chunk starts at line 74208 inside `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, after the register comment and shift definitions. Only the final masks for that register are visible.
- Boundary risk: the chunk ends at line 76622 inside `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_PCS_IN`, before the remaining shifts and all masks for that register.
- Shift/mask pairs must stay synchronized. A correct-looking macro name with a wrong shift or mask can silently misprogram a lane register.
- Override registers commonly encode value plus `*_OVRD_EN` or `*_ATE_OVRD_EN` pairs. Enabling an override with a stale value, or writing a value without its enable bit, can leave lane control in an unexpected state.
- IRQ clear/status names do not encode write-one-to-clear versus read-only behavior. Consumer code must follow hardware semantics from driver code or register documentation.
- FSM fast/skip and override fields can alter calibration sequencing and lane stability. The header only exposes bit positions; it does not document safe ordering.
- Many registers reserve high bits, often with explicit `RESERVED_*` masks. Callers should use named masks and preserve reserved bits during read/modify/write operations.
- Repeated RAWLANE1/RAWLANE2 schemas create mechanical-edit risk: a lane-index typo or accidental divergence would be difficult to spot by visual inspection.
- Integer masks use the `L` suffix and represent 16-bit register fields. Consumers should combine them with appropriately sized unsigned register values.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier register families, and the start of the lane 0 PCS/ATE TX override register are outside this chunk.
- Full RAWLANE0 definitions precede this range; this chunk only includes the tail of lane 0 PCS/ATE coverage.
- RAWLANE3 continues after this range, including the rest of `RX_PCS_IN` and subsequent lane 3 PCS/FSM/IRQ/PMA/control groups.
- Matching register offset definitions and any generated register-list tables are outside this slice.
- Runtime sequencing for IRQ handling, firmware/FSM overrides, ATE use, PMA/PCS handshakes, calibration fast paths, loopback, and lane bring-up is defined by consumer C code or hardware documentation, not by this header chunk.
