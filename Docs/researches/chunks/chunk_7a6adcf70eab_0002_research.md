# Chunk Research: chunk_7a6adcf70eab_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 2498-4772

## Scope

This chunk is a generated AMD DCN 3.0.1 ASIC register shift/mask header slice. It contains preprocessor constants only: 2,194 `#define` macros, split into 1,083 `__SHIFT` constants and 1,111 `_MASK` constants. There are no functions, structs, enum definitions, includes, or executable statements in this range.

The visible register families are mostly display microcontroller interrupt routing and display interrupt status registers:

- `DMCU_*` register fields: 1,212 macros.
- `DISP_INTERRUPT_STATUS*` fields: 818 macros.
- `DC_GPU_TIMER_*` fields: 92 macros.
- `MASTER_COMM_*` and `SLAVE_COMM_*` command/data fields: 70 macros.
- `DC_DMCU_SCRATCH` and a small number of standalone control fields.

The chunk starts in the middle of `DMCU_INTERRUPT_STATUS` masks and ends in the middle of `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` masks.

## APIs And Data Contract

The exported API is the C preprocessor namespace consumed by AMDGPU DC/display code. Each macro name follows the local generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that same field.

The DMCU interrupt groups define status, clear, enable, and microcontroller IRQ-select fields for ABM, static screen, DCPG power domain, VBLANK, OTG timing, DWB, DCCG, DSC, HUBP, DPP, DIG, and DPRX events. Many status fields use paired `*_OCCURRED` and `*_CLEAR` names with the same shift and mask, implying write-one-to-clear or read/write status semantics handled by downstream register-access code.

The `DMCU_INTERRUPT_TO_HOST_EN_MASK` group exposes host-visible interrupt gating for ABM0-3, SCP, UC internal, and UC register read timeout interrupts. The `DMCU_INTERRUPT_TO_UC_EN_MASK*` and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL*` groups expose parallel interrupt routing into the DMCU firmware, including continuation registers for additional OTG, DWB, DCCG, DSC, HUBP, DPP, and DIG events.

The `MASTER_COMM_*` and `SLAVE_COMM_*` groups define mailbox-style data, command, command-send, command-status, parameter-count, and interrupt-enable/status bits used for host/DMCU communication. The chunk does not define register addresses or transaction helpers; it only defines bit positions and masks.

The `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE22` groups expose a chained display interrupt status bitmap. Bit 31 is repeatedly named as the next continuation bit, for example `DISP_INTERRUPT_STATUS_CONTINUE21__DISP_INTERRUPT_STATUS_CONTINUE22`. Visible fields cover OTG vertical/underflow/trap/source-select events, HUBP/DPP underflow and power events, DCCG/DPP/HUBP power-gate interrupts, DSC events, DIG link/audio events, DIO HPD/RX power events, I2C/DDC read or completion events, ABM ready/update events, DCPG domain 8-15 power events, and DRR/v-update timer events.

The `DC_GPU_TIMER_*` groups provide packed per-display timing start positions and GPU timer read controls. Most timer start-position fields are 3-bit values packed at four-bit strides for display pipes D1-D6 or D1-D8, depending on the register.

## Control Flow

There is no runtime control flow in this chunk. Compile-time use is indirect: C code includes this header, passes the macros to AMDGPU/DC register helper macros, and the compiler substitutes integer constants into register read/modify/write operations.

The operational flow implied by the constants is:

1. Read a hardware register or prepare a write value.
2. Use `*_MASK` and `*__SHIFT` pairs to isolate, clear, set, or test a field.
3. For interrupt status registers, test `*_OCCURRED` fields and write matching `*_CLEAR` fields where supported.
4. For routing registers, enable or disable corresponding host/UC/XIRQ bits.
5. Follow display interrupt continuation bits to inspect the next `DISP_INTERRUPT_STATUS_CONTINUE*` register.

The chunk itself also has a generated ordering pattern: all shift definitions for a register group generally appear before all masks for that same group. Consumers must not rely on source order for semantics beyond macro availability.

## State

The state represented here is hardware register layout for DCN 3.0.1 display/DMCU blocks, not software-owned storage.

Important visible state domains include:

- DMCU interrupt state: status and clear bits for ABM, MCP, external software, static screen, DCPG domain power-up/power-down, VBLANK, OTG timing, DWB, DCCG, DSC, HUBP, DPP, DIG, and DPRX events.
- Interrupt routing state: host enable masks, microcontroller enable masks, and XIRQ IRQ selection fields. The enable masks are single-bit gates; the XIRQ selection fields are mostly 2-bit selectors packed at even bit offsets.
- DMCU counters and scratch/control state: `DMCU_INT_CNT*`, checksum sample byte position, microcontroller clock-gating controls, and `DC_DMCU_SCRATCH`.
- Host/firmware mailbox state: master and slave data registers, command byte fields, command send/status flags, parameter byte counts, and interrupt-enable/status flags.
- Display interrupt state: a long continuation bitmap split across `DISP_INTERRUPT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE*` groups. The status chain reaches `CONTINUE22` in this chunk and continues beyond it in the next chunk.
- GPU timer state: timer read value/control and packed timer start positions for v-update, v-startup, v-ready, flip, v-update-no-lock, and flip-away events.

## Dependencies

This header depends on the AMD ASIC register generation pipeline and the DCN 3.0.1 hardware specification for field offsets and masks. The chunk does not show the generator or the register address header; it is only the shift/mask side of the generated contract.

Downstream dependencies are expected to include AMDGPU display code under `drivers/gpu/drm/amd/display` and register helper layers that combine address macros from companion headers with these field macros. Code using these definitions must include the matching DCN 3.0.1 address/header set; mixing this file with another ASIC generation can silently target incorrect bits.

The constants also depend semantically on firmware and hardware behavior:

- DMCU firmware must interpret routed UC/XIRQ interrupt bits consistently with these selectors.
- Display interrupt handlers must understand the continuation-bit chain.
- Register write paths must know which status bits are read-only, write-one-to-clear, or simple enable fields; those access semantics are not encoded in this header.

## Risks And Edge Cases

The chunk begins at line 2498 after the `DMCU_INTERRUPT_STATUS` shift definitions and after masks for ABM1, MCP, external software, SCP, UC internal, timeout, and DCPG domain 0-1 power-up fields. A whole-register analysis must merge with the preceding chunk to get the complete `DMCU_INTERRUPT_STATUS` field set.

The chunk ends at line 4772 after only D1-D4 masks for `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`. The remaining D5-D8 masks and the next `DISP_INTERRUPT_STATUS_CONTINUE23` group are outside this chunk.

Many paired status and clear fields intentionally share the same bit. A parser that deduplicates by mask value would lose important semantic aliases such as `*_OCCURRED` versus `*_CLEAR`.

There are register groups whose continuation bits are encoded as ordinary field masks at bit 31. Consumers must distinguish a continuation indicator from an interrupt source and avoid treating it as a normal serviceable event.

Some field groups have sparse bit allocation. For example, DMCU host enable and status registers skip reserved bits, and XIRQ selector fields are mostly 2-bit values. Code that assumes dense field numbering or derives masks solely from adjacent shifts would be wrong.

The macros use `L`-suffixed hexadecimal constants. This is normal in these generated headers, but register helper code should keep unsigned-width behavior in mind when composing masks around bit 31, such as `0x80000000L`.

There is at least one generated spelling anomaly visible in the I2C fields: `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT` appears without the second `Q` in `REQUEST`. Consumers must use the generated token exactly.

## Unresolved Cross-Chunk References

Previous lines are required for the full `DMCU_INTERRUPT_STATUS` register definition, including its comment header, all shift fields, and the first masks before DCPG domain 2 power-up. Earlier chunks may also define register address macros or preceding DMCU groups that explain how this status register is accessed.

Following lines are required to complete `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` and to cover `DISP_INTERRUPT_STATUS_CONTINUE23` and later display interrupt status groups. The continuation chain visible here explicitly points beyond the chunk through `DISP_INTERRUPT_STATUS_CONTINUE22__DISP_INTERRUPT_STATUS_CONTINUE23`.

The actual users of these macros are not visible in this header slice. Resolving which interrupts are enabled, cleared, or serviced requires cross-referencing AMDGPU/DC source files and companion generated address headers outside this chunk.
