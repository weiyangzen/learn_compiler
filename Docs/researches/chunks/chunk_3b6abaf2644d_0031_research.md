# Chunk Research: chunk_3b6abaf2644d_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 71504-73890

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It is data-only C preprocessor content: register-field comments followed by `#define` constants for bit shifts and masks. It contains no functions, structs, enums, inline helpers, executable code, or include-guard boundaries.

The range starts inside the `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0` definition: the visible first lines are mask macros for that register, while its comment and shift macros are in the previous chunk. It then covers the tail of CR3 lane3 digital/analog TX controls, a large CR3 raw common block, all visible CR3 rawlane0 PCS/FSM/IRQ/PMA/TX/RX/ATE field definitions, and the beginning of the analogous CR3 rawlane1 block. The chunk ends inside `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK`; the visible shift lines and some mask lines are present, but the register's remaining masks continue after line 73890.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `DPCSSYS_CR3_<BLOCK>__<FIELD>__SHIFT` and `DPCSSYS_CR3_<BLOCK>__<FIELD>_MASK`.
- Lines 71504-73890 contain 2,113 `#define` directives: 1,055 `__SHIFT` constants and 1,058 `_MASK` constants under 274 visible register-comment markers.
- The macros encode field positions and bit ranges for 16-bit-style DPCS control/status registers. Most masks are bounded by `0x0000FFFFL`, with many reserved fields named `RESERVED_*`; a few fields use wider-looking 32-bit constants only as the C literal type/format.
- Visible prefix groups are:
  - `DPCSSYS_CR3_LANE3_DIG_ANA` and `DPCSSYS_CR3_LANE3_ANA`: lane3 TX analog/DCC/measurement/termination/clock/miscellaneous fields.
  - `DPCSSYS_CR3_RAWCMN_DIG`: raw common MPLL, common control, common calibration, SRAM, always-on common, reference/range/resistance, supply override, RTUNE, and power-gating fields.
  - `DPCSSYS_CR3_RAWLANE0_DIG`: rawlane0 PCS transfer, RX/TX override, equalization, FSM, IRQ, PMA bridge, TX control, RX control, and ATE fields.
  - `DPCSSYS_CR3_RAWLANE1_DIG`: matching rawlane1 PCS/FSM/IRQ definitions through the partial IRQ mask register at the end of the requested range.

Major visible register families include:

- Lane3 analog TX/DCC controls: `DIG_ANA_TX_DCC_DAC_OVRD_OUT`, `DIG_ANA_TX_DCC_DAC_OVRD_OUT_2`, `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, TX power override, clock override, alternate-bus, ATB measurement, termination-code, and miscellaneous fields.
- CR3 raw common controls: MPLLA/MPLLB override inputs, bandwidth and spread-spectrum override fields, common control bits, MPLL state control, TX calibration code, SRAM init, OCLA, super-analog override, PCS/FW ID code fields, and always-on common RTUNE values for lanes 0-7.
- Always-on common override/status fields: SRAM bitline config, common power-gating override input/output, supply override input, VREF statistics, resistance override, ASIC in/out, reference-range override, and miscellaneous common config.
- Rawlane0 PCS transfer fields: TX and RX override inputs/outputs, PCS input/output status, RX adaptation acknowledgement and figure-of-merit fields, TX pre/main/post direction fields, lane number, ATE override inputs, RX EQ delta/IQ overrides, TX/RX termination controls, RX phase-2 calibration, and master MPLL loop fields.
- Rawlane0 FSM/status fields: FSM override control, memory/status monitors, fast RX startup/adapt/calibration shortcuts, continuous calibration/adaptation flags, common-calibration MPLL/RCAL status, register/memory lock bits, TX DCC flags/status, OCLA enables, TX EQ update flag, and RX IQ phase offset.
- Rawlane0 IRQ fields: reset/REQ/rate/P-state/adapt/phase-2/loopback/DCC/TX IRQ status bits, corresponding clear bits, and IRQ-mask fields.
- Rawlane0 PMA/TX/RX control fields: lane/super/PMA override bridges, TX/RX PMA in/out status, lane RTUNE control, MPHY override, TX FSM/clock/DCC status, and RX LOS/data-enable/offcan/adaptation status.
- Rawlane1 repeats the same PCS and FSM field shape as rawlane0 up to the IRQ mask register, indicating per-lane duplicated hardware register layouts.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that are later consumed by AMDGPU/DC register-access code.

The typical consuming flow is:

1. A DPCS 4.2.0 implementation or register table includes `dpcs_4_2_0_sh_mask.h` together with the matching offset/address header.
2. Register programming helpers refer to symbolic field names and expand the generated `__SHIFT` and `_MASK` macros.
3. Callers build field values by shifting input bits by `__SHIFT`, masking with `_MASK`, and writing or read-modify-writing the associated DPCS register address.
4. Status paths read hardware registers and use these masks to extract calibration, lock, adaptation, interrupt, and analog/PMA state.

This chunk therefore affects execution indirectly. Any incorrect shift or mask changes how later code encodes register writes or decodes hardware status, which can change link bring-up, lane calibration, analog override behavior, interrupt handling, or diagnostics.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants describe hardware state fields rather than owning state. Consumers use them to manipulate DPCS CR3 lane3, raw common, rawlane0, and rawlane1 registers.
- Visible fields touch several hardware state domains: MPLL and SSC setup, common calibration state, SRAM/common power-gating state, RTUNE values, TX/RX analog overrides, TX DCC calibration, RX adaptation/calibration, PMA/PCS handoff state, lane numbering, ATE/test controls, IRQ status/clear/mask state, and OCLA/debug capture enables.
- The repeated rawlane0/rawlane1 definitions imply per-lane state duplication. Code or generator logic must keep the same field layout while changing only the lane instance in the macro name.
- Reserved masks are part of the generated ABI. Consumers should avoid writing nonzero values to reserved fields unless hardware documentation says otherwise.

## Dependencies

- The matching register-offset header for this generated map supplies the actual register addresses. This chunk only provides bit positions and masks.
- Consumers depend on AMDGPU/DC register helper macros that combine a register address with field shift/mask definitions for read, write, and update operations.
- Token-pasting register-table macros likely depend on exact macro spelling, including the `DPCSSYS_CR3_` prefix, rawlane/lane instance numbers, register name, field name, and `__SHIFT`/`_MASK` suffix convention.
- Hardware semantics come from the DPCS 4.2.0 register specification or generator database, which is not visible in this chunk.
- Neighboring chunks are required for complete register definitions at both boundaries: the beginning of `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0` is before this range, and the end of `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK` is after this range.

## Risks And Invariants

- The primary invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently write the wrong hardware bit.
- Field names are part of the source-level API. Renaming `OVRD`, `PMA`, `PCS`, `FSM`, lane numbers, or IRQ suffixes can break token-pasting users even if numeric values stay unchanged.
- The chunk boundaries are not register-aligned. Local validators must not flag the initial extra masks or the final partial IRQ mask as generator corruption without checking adjacent chunks.
- Rawlane0 and rawlane1 blocks are highly repetitive. Copy/paste or generator mistakes can compile while targeting the wrong lane instance or carrying a field layout that belongs to a different lane.
- IRQ registers have separate status, clear, and mask forms with similar names. Confusing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields would change whether code observes, clears, or suppresses events.
- Override-enable and override-value fields appear side by side throughout the analog, PCS, and PMA blocks. Programming a value field without its corresponding override enable, or vice versa, can produce no effect or force unintended hardware behavior.
- Reserved fields dominate many registers. Bulk writes must preserve reserved bits unless the consuming helper deliberately writes a documented reset value.

## Unresolved Cross-Chunk References

- Lines before 71504 contain the comment and shift macros for `DPCSSYS_CR3_LANE3_DIG_ANA_STATUS_0`; this chunk only sees that register's trailing mask lines.
- Lines after 73890 contain the remaining mask definitions for `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK` and likely the rest of rawlane1 IRQ/PMA/TX/RX/ATE definitions.
- The associated offset header is needed to map these field masks to numeric MMIO/register addresses.
- The driver code paths that actually use these macros are outside this chunk, so read/write ordering, lock requirements, polling loops, and reset sequencing cannot be verified here.
- The ASIC generator input or hardware register database is external; this chunk cannot prove whether duplicated field layouts, reserved ranges, and partial-width fields are intentional beyond the generated naming pattern.
