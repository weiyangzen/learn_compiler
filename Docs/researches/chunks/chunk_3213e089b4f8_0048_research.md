# Chunk Research: chunk_3213e089b4f8_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 115263-117690

## Scope

This chunk is a generated shift/mask slice for DCN 4.1.0 DPCSSYS CR2 raw-lane register fields. It contains only C preprocessor `#define` constants and register-name comments. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The requested range starts at the first `#define` for `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP`; its register comment is immediately before the chunk at line 115262. The range ends inside `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR`: the final reserved mask for that register is on line 117691, outside this chunk.

Within the requested range there are 2,139 visible `#define` lines and 289 visible register-comment lines. The macro API follows the generated AMD register-field convention:

- `REGISTER__FIELD__SHIFT` gives the starting bit position.
- `REGISTER__FIELD_MASK` gives the corresponding bit mask, usually with an `L` suffix.
- `RESERVED_*` fields document unused bit ranges and should generally be preserved by read-modify-write consumers.

## APIs And Data Defined

The public API surface is a large set of preprocessor symbols for bitfield encoding and decoding. These symbols are intended for token-pasting register access helpers and register tables that combine a register name, field name, mask, and shift.

Major visible register families include:

- `DPCSSYS_CR2_RAWLANE1_DIG_FSM_*`, continuing lane 1 fast-calibration and finite-state-machine fields for RX power-up, VCO wait/calibration, common MPLL/RCAL status, continuous RX calibration/adaptation, fast calibration flags, CR lock bits, TX DCC status/flags, OCLA controls, TX EQ update, and RX IQ phase offset.
- `DPCSSYS_CR2_RAWLANE1_DIG_IRQ_CTL_*`, defining lane 1 interrupt status, clear, and mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, lane RX-to-TX serial loopback enable, DCC on-demand, and TX reset/request events.
- `DPCSSYS_CR2_RAWLANE1_DIG_PMA_XF_*`, defining lane 1 PMA transfer-interface override, status, RTUNE, MPHY, TX, RX, and supervisor handoff fields.
- `DPCSSYS_CR2_RAWLANE1_DIG_TX_CTL_*` and `DPCSSYS_CR2_RAWLANE1_DIG_RX_CTL_*`, defining lane 1 TX/RX control FSM enables, clock controls, OCLA/data/clock enables, LOS masking, RX data-enable override counters, and continuous calibration/adaptation status bits.
- `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_*`, defining lane 1 PCS/ATE override fields for RX and TX rate, width, pstate, low-power detect, loopback, loss-of-signal thresholding, VCO/reference load override, master MPLL loop control, RX valid override, and TX data/async-data override.
- `DPCSSYS_CR2_RAWLANE2_DIG_*`, covering a complete lane 2 block in this range: PCS TX/RX input/output and override groups, RX equalization and adaptation indicators, lane number/reserved registers, ATE override input, term-control override/input, RX phase-2 calibration, FSM override/status/fast-calibration groups, IRQ control groups, PMA transfer-interface groups, TX control groups, RX control groups, and PCS/ATE mirror groups.
- `DPCSSYS_CR2_RAWLANE3_DIG_*`, covering lane 3 from PCS TX/RX input/output and override groups through FSM fast-calibration/status fields and most IRQ control fields up to the start of the lane RX-to-TX serial-loopback interrupt-clear register.

The chunk is dominated by repeated lane patterns. Lane 2 and lane 3 largely mirror lane 1 field names with the raw-lane index changed, but the chunk boundaries mean lane 1 and lane 3 are partial while lane 2 is substantially complete.

## Control Flow

There is no runtime control flow in this chunk. The control flow exists in consumers that include `dcn_4_1_0_sh_mask.h`, combine these masks and shifts with matching register offset definitions, and perform MMIO reads or writes.

The usual consuming flow is:

1. A DCN 4.0.1 display component includes this header.
2. Register helper macros paste register and field tokens into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.
3. Driver code composes field values or extracts field values with the generated masks and shifts.
4. The resulting register access configures or observes DPCSSYS CR2 raw-lane PCS, FSM, IRQ, PMA, TX control, and RX control state.

Because these are preprocessor constants, an incorrect value can compile cleanly and only appear as wrong hardware behavior at runtime.

## State And Data Effects

This chunk has no mutable software state and performs no reads or writes by itself. It describes packed hardware register fields that other code may read, write, or preserve.

Hardware state represented by the fields includes:

- Raw-lane FSM state, command override controls, memory address monitor, status monitor, fast RX/TX calibration controls, continuous calibration controls, CR lock bits, DCC status/flags, TX EQ update flag, common calibration status, and RX IQ phase offset.
- Interrupt state for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, lane RX-to-TX serial loopback, DCC on-demand, TX reset/request, plus clear bits and mask bits for the same event families.
- PMA handoff and override state for lane MPLL enables, supervisor state, TX/RX requests/resets, async drive/data enables, data enables, loopback controls, MPHY PWM/termination controls, RTUNE request/ack, and RX adaptation phase-adjust mapping.
- TX and RX control state for lane control FSM enablement, clock enable/select, RX loss-of-signal masking, RX data-enable override timing, off-canonical and adaptation continuous status, and UPCS OCLA data/clock enablement.
- PCS handoff and ATE override state for TX/RX reset/request, pstate, width, rate, low-power detect, MPLL select/enable, master MPLL states, detector request/result, signal-valid/clock-enable indicators, loss-of-signal thresholds, VCO/reference load values, equalizer settings, adaptation request/ack/FOM, TX/RX termination controls, and RX phase-2 calibration request/ack.

Names ending in `*_STATUS`, `*_MON`, `*_ACK`, `*_OUT`, `*_IN`, `*_DONE`, `*_RESULT`, or `*_FOM` are likely status or handoff observations by naming, while names ending in `*_OVRD_VAL`, `*_OVRD_EN`, `*_CLR`, `*_MSK`, `*_CTL`, or `*_REQ` are likely control or side-effect fields. The header does not encode access permissions, reset values, or write-one-to-clear semantics, so those must be verified in consumers or hardware documentation.

## Dependencies

- Direct in-tree include users of `dcn_4_1_0_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`.
- Absolute register addresses are not defined in this chunk. The matching DPCSSYS raw-lane offsets are visible in generated `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/*_offset.h` files, for example lane 1 `FAST_RX_PWRUP` at `0x312f`, lane 2 `PCS_XF_TX_OVRD_IN` at `0x3200`, and lane 3 `IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR` at `0x3356` in several DPCS offset headers.
- Runtime access depends on AMD display/amdgpu MMIO helper macros and register table definitions outside this header.
- The file is generated from an ASIC register database. The source-of-truth for field meanings, reset values, side effects, and access permissions is external to this chunk.
- Neighboring chunks in the same oversized header provide the immediately preceding lane 1 definitions and the continuation of lane 3 after this interrupt-clear register.

## Risks And Invariants

- Numeric fidelity is the key invariant. A single wrong shift or mask can corrupt unrelated bits in a packed 16-bit hardware register while still compiling.
- The lane index is part of the API. Lane 1, lane 2, and lane 3 symbols are not interchangeable unless higher-level code deliberately aliases or maps them.
- Many names are nearly identical across lane instances and across status, clear, mask, and override registers. Search/replace errors can target the wrong lane, the wrong interrupt register, or the wrong direction of a PCS/PMA handoff.
- `*_OVRD_VAL` and `*_OVRD_EN` fields must be paired correctly by consumers. Setting an override value without its enable may have no effect; setting the enable with a stale value may force an unintended PHY state.
- Interrupt status, clear, and mask fields have similar names but different side effects. Consumers must not treat `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields as equivalent.
- Reserved masks are part of the generated layout. Consumers should preserve reserved bits unless hardware documentation explicitly states that a full overwrite is safe.
- The chunk contains partial register definitions at both boundaries, so chunk-local completeness checks can produce false positives unless neighboring lines are included.

## Unresolved Cross-Chunk References

- The register comment for `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP` is on line 115262, immediately before this chunk. The chunk begins with that register's first shift definition at line 115263.
- The lane 1 FSM fast TX common-mode and RX-detect definitions, plus earlier lane 1 PCS/FSM setup fields, are outside this chunk and are needed to reconstruct the complete lane 1 raw-lane block.
- The final reserved mask for `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR` is on line 117691, immediately after this chunk. Later lane 3 IRQ fields such as `DCC_ONDMD_IRQ`, `TX_RESET_IRQ`, and `TX_REQ_IRQ` also continue after the requested range.
- Absolute register address selection and instance routing are unresolved here and require the generated DPCS offset headers plus the DCN 4.0.1 register-access tables.
- Read/write permissions, reset values, sequencing requirements, and write-one-to-clear behavior are not encoded in this header slice and must be resolved from driver usage or hardware register documentation.
