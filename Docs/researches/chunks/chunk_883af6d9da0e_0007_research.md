# Chunk Research: chunk_883af6d9da0e_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 14323-16703

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 shift/mask register header. It contains C preprocessor constants for `DPCSSYS_CR0_RAWLANE*` digital lane register fields. There are no functions, structs, enums, variables, include directives, conditional compilation blocks, or executable C statements in this range.

The API surface is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's starting bit.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

The range contains 2,111 `#define` lines over 271 visible register names: 1,053 shift macros and 1,058 mask macros. The imbalance is caused by chunk boundaries. The first visible lines are only masks for the tail of `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`, while the final line is only the first shift for `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`.

## APIs And Data Defined

Major macro families visible in this chunk:

- `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_*` and `DPCSSYS_CR0_RAWLANE0_DIG_RX_CTL_*`: tail of lane 0 TX/RX control definitions. The visible fields cover TX FSM wait/RX-detect masks, TX clock enable/selection and async beacon wait time, TX DCC continuous status, TX OCLA/UPCS observation enables, RX FSM enable and rate-change behavior, RX LOS mask timing, RX data-enable override timing, RX off-cancel/adaptation continuous status, and RX UPCS observation.
- `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_*` and related PCS tail registers: lane 0 ATE and secondary override fields for RX/TX rate, width, P-state, low-power-detect, loopback, MPLL, async TX enable/data, DETRX request, VBOOST, IBOOST level, TX beacon, LOS LFPS/threshold, adaptation/off-cancel controls, VCO/reference load overrides, RX valid override, and secondary TX data/async/serial-loopback override inputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_PCS_XF_*`: full lane 1 PCS cross-interface block. It defines TX and RX override inputs, live PCS inputs and outputs, ACK/valid/FOM fields, RX-directed TXPRE/TXMAIN/TXPOST fields, lane number, reserved registers, ATE overrides, RX equalization override values, RX phase-2 calibration handshake fields, TX/RX termination controls, master MPLL loop enables, RX valid override output, and secondary TX override inputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_FSM_*`: lane 1 FSM, debug, fast-path, lock, and calibration status fields. These include FSM jump address/enable/start/override/break controls, memory address and FSM status monitors, one-bit fast RX/TX calibration controls, continuous RX calibration/adaptation fast controls, `FAST_FLAGS`, CR register/memory locks, TX DCC flags/status, OCLA selectors, TX equalization update flag, common-calibration RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_*`: lane 1 IRQ status, clear, and mask registers. Visible events include RX reset, RX request, RX rate, RX P-state, RX adaptation request/disable, lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback enable, DCC on-demand, TX reset, and TX request. Most per-event registers expose bit 0 plus reserved upper bits; `IRQ_MASK` and `IRQ_MASK_2` pack multiple mask bits.
- `DPCSSYS_CR0_RAWLANE1_DIG_PMA_XF_*`: lane 1 PMA cross-interface fields for lane override/input/output, support override/input, TX PMA output and PMA input signals, RX PMA output/input signals, lane RTUNE control, MPHY override input/output fields, and RX adaptation PMA output state.
- `DPCSSYS_CR0_RAWLANE1_DIG_TX_CTL_*` and `DPCSSYS_CR0_RAWLANE1_DIG_RX_CTL_*`: lane 1 TX/RX control and status fields corresponding to lane 0's visible control schema, including TX FSM timing, clock control, DCC continuous status, OCLA/UPCS observation, RX FSM behavior, LOS masking, RX data-enable override timing, and off-cancel/adaptation continuous status.
- `DPCSSYS_CR0_RAWLANE1_DIG_PCS_XF_ATE_*`: lane 1 manufacturing/test override fields for RX/TX rate, width, P-state, LPD, loopback, MPLL, async TX, DETRX, VBOOST, IBOOST, TX beacon, LOS, adaptation/off-cancel, VCO/reference load, RX valid, and secondary TX override paths.
- `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_*`, `DPCSSYS_CR0_RAWLANE2_DIG_FSM_*`, `DPCSSYS_CR0_RAWLANE2_DIG_IRQ_CTL_*`, `DPCSSYS_CR0_RAWLANE2_DIG_PMA_XF_*`, `DPCSSYS_CR0_RAWLANE2_DIG_TX_CTL_*`, `DPCSSYS_CR0_RAWLANE2_DIG_RX_CTL_*`, and `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_*`: lane 2 repeats the lane 1 schema with the lane index changed. The visible groups cover complete PCS, FSM, IRQ, PMA, TX control, RX control, ATE override, MPLL loop, RX valid override, and secondary TX override definitions for lane 2.
- `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`: the chunk ends at the first shift macro for lane 3 TX PCS override input, `PSTATE__SHIFT`. The rest of this register and the subsequent lane 3 blocks are outside this range.

## Control Flow

There is no runtime control flow. The requested lines are unconditional preprocessor declarations and register group comments. The only ordering is generated register-map ordering: a `//<REGISTER>` comment is followed by that register's shift macros and then its mask macros.

Downstream behavior is supplied by AMDGPU/DC code that includes this header, pairs these field constants with matching DPCS 4.2.2 register offsets, and uses register read/write or read-modify-write helpers to program hardware.

## State And Data Effects

This chunk has no direct state effects. It does not access MMIO, allocate memory, mutate driver data, acquire locks, poll hardware, or define storage.

The macros indirectly describe hardware state layout:

- PCS and PMA cross-interface fields describe override and observed signal paths for reset, request, P-state, LPD, width, rate, data enable, async data, valid, clock, ACK, loopback, term, equalization, and PMA control/status signals.
- ATE fields expose test/manufacturing override value and enable bits. Most override registers pair a value bit or small value field with an `*_OVRD_EN` bit.
- IRQ fields define status, clear, and mask bit locations for lane state changes and calibration/link events.
- FSM fields expose debug and calibration sequencing controls, including forced jumps, command start, break, state monitoring, CR locks, fast-path calibration controls, and status flags.
- TX/RX control fields define lane bring-up and observation bit locations for FSM enables, clock selection, LOS timing, data-enable timing, DCC/off-cancel/adaptation continuous status, and OCLA/UPCS observation.

Incorrect constants would compile normally but can cause runtime register accesses to touch the wrong lane field or reserved bits.

## Dependencies

Visible and inferred dependencies:

- The matching register address macros for these names live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, for example `ixDPCSSYS_CR0_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN`, `ixDPCSSYS_CR0_RAWLANE2_DIG_IRQ_CTL_IRQ_MASK`, and `ixDPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`.
- Runtime consumers depend on AMDGPU/DC register access helpers that combine the `ix*` address constants with these `*_MASK` and `*__SHIFT` constants.
- The macro namespace is global after inclusion. It assumes translation units do not mix incompatible ASIC shift/mask headers that define the same register field names differently.
- Semantic correctness depends on the external AMD ASIC register database or generator that produced the header. This source slice cannot independently prove the silicon bit assignments.
- `RAWLANE1` and `RAWLANE2` are mechanically repeated lane instances. The header does not provide an indexed abstraction, so callers must select the correct lane-specific offset and field macros.

## Risks And Invariants

- Boundary risk: line 14323 starts inside `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`. The register comment and all shift macros for this register are before this chunk; only the masks for `TX_WAIT_MPLL_OFF_TIME`, the RX-detect allow bits, and reserved bits are visible.
- Boundary risk: line 16703 starts `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` with only `PSTATE__SHIFT`. The rest of the lane 3 TX override register, including all masks, is in the next chunk.
- Shift/mask pairs must remain synchronized. A correct-looking macro name with a stale shift or mask would silently corrupt register field operations.
- Many registers include explicit `RESERVED_*` masks. Consumers should preserve reserved bits during read-modify-write sequences unless hardware documentation states otherwise.
- Override fields commonly require both a value and an enable bit. Setting an enable with a stale value, or writing a value without enabling the override, can leave lane state different from caller intent.
- IRQ clear/status names do not encode access semantics such as write-one-to-clear or read-only. Those semantics must come from the hardware documentation or consumer code.
- FSM fast, skip, override, jump, and lock fields can alter calibration sequencing. This header exposes bit positions only; it does not define safe ordering, delays, or readiness checks.
- Repeated RAWLANE schemas are high risk for mechanical edits. A lane-number typo can target the wrong physical lane while preserving a plausible macro name.
- The masks use the `L` suffix and are formatted as 16-bit field masks, often with leading zeroes. Consumers should combine them with appropriately sized register values and avoid sign-sensitive arithmetic assumptions.

## Unresolved Cross-Chunk References

- The file-level license, include guard, generated-file metadata, earlier register families, and most RAWLANE0 definitions are outside this range.
- The beginning of `DPCSSYS_CR0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL` precedes line 14323; a merged report must stitch its shift definitions and comment from the previous chunk.
- RAWLANE3 continues after line 16703, including the rest of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` and subsequent lane 3 PCS/FSM/IRQ/PMA/control groups.
- Matching address constants are outside this file chunk in `dpcs_4_2_2_offset.h`; any caller analysis must pair this shift/mask header with that offset header.
- Runtime sequencing for lane bring-up, IRQ handling, calibration fast paths, ATE overrides, loopback, PMA/PCS handshakes, and reserved-bit preservation is defined by consumer C code or hardware documentation, not by this header slice.
