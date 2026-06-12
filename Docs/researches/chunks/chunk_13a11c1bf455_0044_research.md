# Chunk Research: chunk_13a11c1bf455_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 102526-103385

## Scope

This chunk is the closing slice of the generated DPCS 4.2.0 shift/mask header. It contains bitfield `__SHIFT` and `_MASK` preprocessor constants for `DPCSSYS_CR4_RAWLANEX_DIG_*` lane, PCS, FSM, IRQ, PMA, TX control, RX control, and ATE override registers, then closes the header with `#endif`.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. It starts inside the `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK` register definition: the two `__SHIFT` macros for that register are on lines 102524-102525 outside this chunk, while the two `_MASK` macros are visible here. It ends at the file-level include guard close.

## APIs And Data Defined

- The public API surface is generated `#define` constants named like `DPCSSYS_CR4_RAWLANEX_DIG_<BLOCK>_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR4_RAWLANEX_DIG_<BLOCK>_<REGISTER>__<FIELD>_MASK`.
- Visible constants describe bit positions and masks within 16-bit CR-style DPCS registers. Most masks occupy low 16 bits and use the `L` suffix, commonly with reserved fields covering the unused upper bits of each register.
- The chunk contains 748 visible `#define` lines and 108 visible register comment headers. Because the first register is entered mid-definition, the visible comment count does not include `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK`.
- Register fields follow a repeated value/enable override idiom: `*_OVRD_VAL` or signal value bits are paired with `*_OVRD_EN` bits, allowing test, ATE, firmware, or control logic to force TX/RX/PMA/PCS behavior.

Major visible register families include:

- PCS-XF receive adaptation and equalization: `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_TXPRE_DIR`, `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, `LANE_NUMBER`, RX EQ delta IQ override, RX/TX termination control, RX equalizer override registers, phase-2 calibration, RX valid override, and ATE RX/TX override registers.
- PCS-XF ATE and reserved registers: broad ATE override bits for RX/TX reset, request, adaptation enable, data enable, rate, width, pstate, low-power detect, loopback, VCO/ref load values, LOS/LFPS thresholding, continuous adaptation, TX async/beacon/vboost/iboost controls, and master MPLL loop bits.
- Digital FSM control and status: FSM jump/override/break control, memory-address monitor, state/status flags, fast-path RX startup/adaptation/calibration flags, common-calibration status, continuous calibration/adaptation selectors, DCC flags/status, OCLA enables, TX EQ update flag, CR register/memory locks, and RX IQ phase offset.
- IRQ control: one-bit status and clear registers for RX reset/request/rate/pstate/adapt events, TX reset/request events, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback enable, DCC on-demand IRQ, plus two IRQ mask registers.
- PMA-XF bridge and lane control: lane MPLL A/B override input/output, supervisor state override and PMA input, TX/RX PMA request/reset/data/async/beacon/loopback overrides, PMA ACK inputs, lane retune request and acknowledge, MPHY PWM/term/async overrides, and RX adaptation phase-adjust mapping.
- TX/RX control: TX FSM and clock controls, DCC continuous status, TX/RX OCLA observability controls, RX FSM enable/rate-change policy, LOS mask count, RX data-enable override timing, and RX off-cancel/adaptation continuous status.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants used by register access helpers, register-table definitions, or bitfield update macros in AMD display code.

The typical consuming flow is:

1. A DCN/DPCS implementation includes `dpcs_4_2_0_offset.h` for `ixDPCSSYS_CR4_RAWLANEX_DIG_*` register indices and this header for field shifts/masks.
2. Token-pasting helper macros build a field name from a register and field symbol, then use the `__SHIFT` and `_MASK` constants to compose, extract, or update a bitfield.
3. MMIO or indirect-register helpers use the corresponding `ix...` offset from `dpcs_4_2_0_offset.h` and the mask/shift from this file to read, modify, or write DPCS hardware state.

Incorrect constants in this chunk can therefore redirect later branch decisions indirectly: a status poll can test the wrong bit, an IRQ mask can suppress or expose the wrong event, or an override write can force the wrong lane/TX/RX/PMA signal even though this header itself contains no branches.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Its constants define the compile-time contract for hardware register bit layout.
- Hardware state reached through consumers includes lane request/reset handshakes, RX/TX data enable, adaptation and calibration requests, equalization parameters, termination settings, lane/MPLL supervision, PMA retune, TX/RX clocking, IRQ status/clear/mask state, FSM debug/override state, and ATE/test-mode controls.
- Many registers have explicit reserved masks. Consumers should preserve reserved bits during read-modify-write operations and should not treat reserved fields as available software state.
- Several fields are single-bit status, clear, mask, or enable bits at bit 0, but not all registers are one-bit: multi-bit value fields include RX adaptation figure-of-merit, TX pre/main/post direction, termination controls, equalizer override values, FSM jump address, IRQ mask aggregates, wait/count controls, LOS thresholds, VCO/ref load values, and PMA phase-adjust maps.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h` for DCN 3.1 resource/register setup.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; it supplies `ixDPCSSYS_CR4_RAWLANEX_DIG_*` register indices such as `ixDPCSSYS_CR4_RAWLANEX_DIG_FSM_FAST_FLAGS`, `ixDPCSSYS_CR4_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, and `ixDPCSSYS_CR4_RAWLANEX_DIG_PMA_XF_TX_OVRD_OUT`.
- Consumers depend on AMD display register helper macros that paste register and field names into the generated `__SHIFT`/`_MASK` symbols. Exact spelling and suffix shape are therefore part of the API.
- Neighbor generated DPCS revisions, including `dpcs_4_2_2_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`, contain closely related field layouts. They can help compare generated style but are separate ASIC contracts.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong mask or shift can silently corrupt hardware programming while still compiling cleanly.
- Shift/mask pairs must remain aligned. For each field, `MASK` should cover exactly the bit range implied by `SHIFT` and field width; mismatches would break field composition/extraction macros.
- The chunk begins mid-register. Local validation must account for `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK__RX_ADAPT_ACK__SHIFT` and `...__RESERVED_15_1__SHIFT` being outside this line range.
- The file closes at line 103385, so no later chunk completes any definitions after `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_2`.
- Reserved masks are intentional and should usually be preserved on writes. Treating `RESERVED_*` fields as writable feature bits is risky.
- Status and clear registers have similar names but different semantics, for example `RX_REQ_IRQ` versus `RX_REQ_IRQ_CLR`. Token-pasting or manual selection mistakes can convert a status read into a clear write target, or mask the wrong interrupt source.
- Override value and override enable bits are often adjacent but semantically distinct. Setting only a value bit without the enable bit, or setting an enable bit with an unintended value, can leave hardware behavior unchanged or force an unintended lane state.
- Several independent control domains share similar signal names across PCS, PMA, TX_CTL, RX_CTL, ATE, and IRQ blocks. Prefix preservation is important because fields like loopback, reset, data enable, async enable, and adaptation request recur in different hardware paths.
- Manual edits are high risk because this is a generated register-map header. Corrections should normally come from the authoritative register database or a clearly documented hardware erratum.

## Unresolved Cross-Chunk References

- Lines before 102526 contain the include guard, license, earlier DPCS register families, and the missing `__SHIFT` macros for the opening `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_ADAPT_ACK` register.
- Runtime code that actually reads or writes these fields is outside this chunk; this report only sees the generated bit layout, not the call sites or sequencing requirements.
- Field semantics beyond the symbolic names, including reset values, read/write permissions, write-one-to-clear behavior, and hardware side effects, require hardware documentation or consuming code review.
- Absolute register access requires the corresponding `ix...` offsets from `dpcs_4_2_0_offset.h` plus the indirect/MMIO access mechanism used by the DCN 3.1 display code.
- The generator source for this ASIC register header is not visible in the chunk, so the reason for reserved gaps, duplicated idioms, and exact register ordering remains external.
