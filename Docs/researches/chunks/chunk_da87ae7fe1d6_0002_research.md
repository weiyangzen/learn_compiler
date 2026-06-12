# Chunk Research: chunk_da87ae7fe1d6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 2383-4888

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 shift/mask register-field header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `DCPG_INTERRUPT_DEST2` field list, after the corresponding `__SHIFT` definitions for that register have already appeared in the previous chunk. It ends inside `MCIF_WB_BUF_1_STATUS`, before the following `MCIF_WB_BUF_1_STATUS2` and later MCIF writeback definitions. Within the range there are 2,145 `#define` directives: 1,065 `__SHIFT` field-position macros and 1,080 `_MASK` bit-mask macros.

Visible address blocks and register groups cover interrupt destination routing, DMU/DCPG power and clock controls, DMCUB memory/mailbox/interrupt registers, DWB top-level and color-pipeline fields, and the beginning of MCIF writeback buffer manager fields.

## APIs And Data Defined

- The public API is a set of generated macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the bit position of a field within a hardware register.
- `_MASK` macros define the field's bit mask, usually a `0x...L` integer literal.
- These constants are consumed by token-pasting register helpers such as `FN(reg, field)`, `FD(reg##__##field)`, `DMUB_SF(reg, field)`, `SF(reg, field, mask_sh)`, and related `REG_GET`/`REG_UPDATE`/IRQ table macros.

Major field families visible in this chunk include:

- Interrupt destination registers for `MMHUBBUB`, `WB`, `DCHUB`, `MPC`, `OPTC`, `OTG0` through `OTG5`, `DIG`, `I2C_DDC_HPD`, `HDCP`, `DIO`, `DCIO`, `HPD`, `AZ`, `AUX`, `DSC`, and `HPO`. These map display, audio, HPD, AUX, HDCP, writeback, hub, timing generator, and encoder interrupt sources into destination bits.
- `DCPG_INTERRUPT_DEST2` tail masks for domains 16-25 power-up and power-down destination fields. The matching shifts are outside this chunk.
- DMU miscellaneous controls: `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, SMU interrupt control, deep-sleep force controls, and LONO clock-gating delay controls.
- DCPG domain power-gating config/status fields for domains 0-3, 16-19, and 22-25, plus DCPG interrupt status/control fields grouped across three registers.
- DMCUB region, memory-window, interrupt, security, mailbox, scratch, timer, GPINT, fault-address, and host-interrupt fields. This includes `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, `DMCUB_INTERRUPT_STATUS`, `DMCUB_INTERRUPT_TYPE`, register inbox/outbox status/message fields, `DMCUB_CNTL`, `DMCUB_SEC_CNTL`, and `HOST_INTERRUPT_CSR`.
- DWB top and DWBCP fields: DWB clock enable, memory power, frame-capture window and source geometry, update locking, CRC control/value/mask fields, output formatting, overflow status/counters, soft reset, HDR multiplier, gamut remap mode/coefficients, output gamma control, LUT index/data/control, and RAM A/RAM B piecewise-region descriptors.
- MCIF writeback start: buffer-manager software control/status, luma/chroma pitch, and the first buffer status register fields through `MCIF_WB_BUF_1_STATUS__MCIF_WB_BUF_1_DISABLE_MASK`.

## Control Flow

There is no runtime control flow in this header slice. Runtime effects occur only after other C code includes this generated header and uses its constants to build field descriptors.

The normal consuming flow is:

1. A DCN 4.1.0 implementation includes `dcn_4_1_0_offset.h` and this `dcn_4_1_0_sh_mask.h` header.
2. Register-list macros paste register and field names into symbols such as `DMCUB_INTERRUPT_ENABLE__DMCUB_GPINT_IH_INT_EN__SHIFT` and `DMCUB_INTERRUPT_ENABLE__DMCUB_GPINT_IH_INT_EN_MASK`.
3. The resulting shift/mask values populate register-shift and register-mask tables, or are passed through register helper macros.
4. Runtime code reads, writes, or updates MMIO registers using those tables.

Examples of visible consumers outside this chunk include DCN 4.1.0 DMUB code toggling `DMCUB_INTERRUPT_ENABLE.DMCUB_GPINT_IH_INT_EN` and acknowledging `DMCUB_INTERRUPT_ACK.DMCUB_GPINT_IH_INT_ACK`, DCN 4.1.0 IRQ code mapping `DMCUB_OUTBOX1_READY_INT_EN/ACK`, shared MMHUBBUB writeback code using `MCIF_WB_BUFMGR_SW_CONTROL` and `MCIF_WB_BUFMGR_STATUS` fields, and DWB color-management code using `DWB_OGAM_CONTROL` and related LUT fields.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe hardware state layout for later MMIO access.
- Hardware state affected by consumers includes interrupt routing and acknowledgement, power-gating domains, display clock/deep-sleep controls, DMCUB firmware communication, DMCUB fault/status reporting, DWB frame-capture/output formatting/CRC/gamma/gamut state, and MCIF writeback buffer-manager state.
- For one-bit fields, the shift and mask are usually direct powers of two. Multi-bit fields encode widths and positions, such as `DMU_CLK_CNTL__DMCUB_DMCUBCLK_SRC_SEL_MASK`, DWB window geometry masks, DMCUB address masks, OGAM LUT/region masks, and MCIF current-line/buffer-tag masks.
- Some field names contain words like `MASK`, `ACK`, `STATUS`, `CURRENT`, or `CLEAR` as hardware-field names. These are semantic fields, not metadata about this generated file.

## Dependencies

- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; it supplies register offsets and base indexes for the registers whose fields are described here.
- DCN 4.1.0 DMUB code includes this header through `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c` and `dmub_dcn401.h`.
- DCN 4.1.0 IRQ setup includes this header through `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`.
- Shared display helpers in `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h` define token-pasting field access patterns such as `FN(reg_name, field)` and depend on exact generated names.
- Shared DWB and MMHUBBUB/writeback modules consume fields visible here, including `sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.h`, `dcn30_dwb_cm.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.h`.
- The authoritative hardware register database or generator is not present in this chunk; this header is a generated output and should be treated as an ASIC contract.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong shift or mask can compile cleanly while causing reads or writes to target the wrong bits in a hardware register.
- Register and field names are part of the API. Token-pasting consumers require exact spelling, instance numbers, and suffixes.
- Shift/mask pairs must remain semantically paired. This chunk starts with masks whose shifts are in the previous chunk, so chunk-local validation must account for cross-boundary pairs.
- Several field names intentionally end with `_MASK` as part of the hardware field name, producing macros like `DCPG_INTERRUPT_CONTROL_1__DOMAIN0_POWER_UP_INT_MASK_MASK` and `DWB_OVERFLOW_STATUS__DWB_DATA_OVERFLOW_MASK_MASK`. These doubled suffixes are expected in generated AMD register headers.
- Interrupt field groups are regular but not interchangeable. `ENABLE`, `ACK`, `STATUS`, and `TYPE` fields for DMCUB interrupts often share bit positions, but they belong to distinct registers with different side effects.
- Repeated instance blocks such as `OTG0` through `OTG5`, DCPG domains, DMCUB region windows, and OGAM RAM A/B regions rely on consistent instance numbering. Copying a field across instances can target the wrong pipe, domain, mailbox, or LUT RAM.
- DWB OGAM region fields encode LUT offsets and segment counts for many region pairs. Width or position mistakes can corrupt color conversion rather than failing at compile time.
- MCIF writeback fields control buffer selection, locks, interrupt enables, overrun reporting, and active/disabled status. Incorrect masks can affect writeback capture synchronization or error handling.
- The header is not standalone at this range. The include guard opens earlier and closes much later in the full file.

## Unresolved Cross-Chunk References

- Lines before 2383 contain the include guard, earlier DCN 4.1.0 field groups, and the `DCPG_INTERRUPT_DEST2__...__SHIFT` macros paired with the initial masks visible here.
- Lines after 4888 continue `MCIF_WB_BUF_1_STATUS`, add `MCIF_WB_BUF_1_STATUS2`, later MCIF writeback buffer registers, and the rest of the generated DCN 4.1.0 field map.
- Absolute register addresses cannot be resolved from this chunk alone; they require `dcn_4_1_0_offset.h` plus base-address macros used by each consumer.
- Runtime semantics for interrupt ordering, DMCUB mailbox protocols, DWB programming sequences, and writeback buffer ownership live in implementation files outside this header.
- The generator inputs that explain reserved gaps, missing domains, field widths, and block ordering are outside the repository slice visible here.
