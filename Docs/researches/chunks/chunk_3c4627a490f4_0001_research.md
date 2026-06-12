# Chunk Research: chunk_3c4627a490f4_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`  
Line range: 1-2435

## Scope

This chunk is the opening slice of the generated DCN 3.6.0 register shift/mask header. It starts with the AMD MIT-style license, opens the `_dcn_3_6_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for hardware register bit positions and masks.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible address blocks cover HDA/Azalia audio controller and endpoint fields, DCCG display-clock generation fields, DC perfmon instances, DMCUB/RBBMIF/DMU fields, GPU timer fields, and the first part of the display interrupt status chain. The chunk ends in the middle of `DISP_INTERRUPT_STATUS_CONTINUE13`, after the `DCPG_IHC_DOMAIN7_POWER_UP_INTERRUPT__SHIFT` definition and before the remaining shifts and masks for that register.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give the low bit position of a field, for example `GLOBAL_CONTROL__CONTROLLER_RESET__SHIFT`, `DENTIST_DISPCLK_CNTL__DENTIST_DISPCLK_WDIVIDER__SHIFT`, and `DISP_INTERRUPT_STATUS__DC_HPD1_INTERRUPT__SHIFT`.
- `_MASK` constants give the already-shifted bit mask for the same field, for example `GLOBAL_CONTROL__CONTROLLER_RESET_MASK`, `DENTIST_DISPCLK_CNTL__DENTIST_DISPCLK_WDIVIDER_MASK`, and `DISP_INTERRUPT_STATUS__DC_HPD1_INTERRUPT_MASK`.
- This chunk has 2,160 visible `#define` lines: one include-guard define, 1,086 shift macros, and 1,073 mask macros. The shift/mask mismatch is expected for this partial range because the chunk ends in a register's shift section before its masks.
- HDA/Azalia definitions include global capabilities, version, payload capability, reset/flush/unsolicited-response control, wake/status, stream interrupt enable/status bits, wall clock, stream synchronization, CORB/RIRB DMA pointers and controls, immediate command/response registers, DMA position buffers, and endpoint/input-endpoint immediate command data/index pairs for controller instances 0 and 1.
- DCCG definitions include display and DPP clock divider/toggle/status fields, PHY PLL pixel clock resync controls for PHY A-E, DP/DTB/DSC/DPP DTO phase/modulo fields, clock-gating delay registers, source-select and enable fields for DP stream clocks, HDMI stream clocks, symbol clocks, DTB clocks, reference clocks, audio DTOs, VSYNC counters/latches/interrupts, soft reset, and root/gate disable controls.
- DC perfmon definitions cover `DC_PERFMON0`, `DC_PERFMON1`, and `DC_PERFMON2` counter control, control2, state, monitor control, monitor control2, interrupt/value misc, current value low, high/read-select, and low registers.
- DMU/RBBMIF definitions include DMCUB security level/trust/source-id fields, RBBMIF timeout delay and request hold fields, timeout client status bitmaps, interrupt timeout address/op/read-write/ack/mask fields, per-client timeout disable bits for clients 0-38, and RBBMIF state/FIFO/invalid-access status fields.
- IHC/timer/interrupt definitions include GPU timer start-position fields for vupdate/vstartup, GPU timer read/read-select fields, and chained `DISP_INTERRUPT_STATUS*` masks for underflow, OTG snapshots/triggers/vsync events, DP training/stream-disable, HPD/RX, AUX completion, RBBMIF timeout, GTC sync, perfmon, DPP/WB/MPC/MPCC/HUBBUB/DCPG events.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants used by register access helpers and generated register tables elsewhere in the AMD display driver.

The consuming flow is typically:

1. A DCN 3.6.0 implementation file includes this header and the matching offset header.
2. Register field update/read helpers paste register and field tokens into `REG__FIELD__SHIFT` and `REG__FIELD_MASK` macro names.
3. The helper uses the mask and shift to extract, compose, clear, or update fields in a 32-bit or smaller MMIO register value.
4. Hardware state changes happen only when consumer code writes the resulting value through MMIO helpers.

This chunk therefore influences control flow indirectly: incorrect masks or shifts can make later display, audio, interrupt, or clock code test or program the wrong bits, which can alter initialization, interrupt dispatch, clock enablement, timeout handling, and performance counter behavior.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register layout state for DCN 3.6.0.
- Consumer-visible state includes HDA controller reset, CORB/RIRB DMA state, unsolicited response and stream interrupts, DCCG clock sources/enables/gates, DTO phase/modulo programming, soft reset bits, VSYNC latch/counter state, perfmon counters and interrupts, RBBMIF timeout diagnostics, GPU timer snapshots, and display interrupt status chains.
- Several registers use write/ack or status/mask pairs in the same bit positions, such as perf counter status/ack fields and VSYNC latch interrupt/clear fields. Consumers must know the hardware access semantics; this header only gives bit layout.
- Chained display interrupt fields use `DISP_INTERRUPT_STATUS_CONTINUE*` bits, usually at bit 31, to indicate continuation into the next status register. Correct handling depends on code outside this header walking the chain consistently.

## Dependencies

- The matching offset header for the same ASIC generation is expected to be `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; it supplies register addresses while this file supplies field positions and masks.
- Consumers are AMD display/DCN register access code that use generated register lists and helpers to read, write, or update fields by token-pasting these names.
- The constants depend on the generated ASIC register database for DCN 3.6.0. The source generator is not visible in this chunk.
- The visible HDA/Azalia fields depend on controller/endpoint register names that must match offset-table names for `AZCONTROLLER*`, `AZENDPOINT*`, and `AZINPUTENDPOINT*`.
- DCCG, perfmon, RBBMIF, DMU, and IHC definitions depend on corresponding driver code that understands clock, interrupt, timeout, and performance-monitor semantics.

## Risks And Invariants

- The main invariant is exact bitfield fidelity. A single wrong shift or mask can silently corrupt MMIO field extraction or updates.
- Shift and mask macros must stay paired by exact register and field spelling. Token-pasting consumers rely on names, not on a typed schema.
- Some fields intentionally share bit positions with clear/ack aliases, for example interrupt status and clear fields. Duplicate shifts or masks are not automatically errors.
- Some masks use high bits such as `0x80000000L`; consumers must avoid signedness surprises when values are promoted or compared.
- Repeated instance blocks, such as `AZCONTROLLER0`/`AZCONTROLLER1`, `OTG0`-`OTG3`, `SYMCLKA`-`SYMCLKE`, and `DC_PERFMON0`-`DC_PERFMON2`, are structurally similar but not interchangeable. Copying a field prefix or instance number incorrectly would compile if the macro exists but target the wrong hardware field.
- The include guard opens in this chunk but closes much later in the file. This line range is not a standalone compilable header.
- The requested range ends mid-register, so chunk-local validation will report missing masks for `DISP_INTERRUPT_STATUS_CONTINUE13` fields visible at lines 2423-2435 unless it accounts for continuation in the next chunk.

## Unresolved Cross-Chunk References

- Lines after 2435 contain the rest of `DISP_INTERRUPT_STATUS_CONTINUE13`, including additional HUBP0 fields and the masks for the shifts visible at the end of this chunk.
- Later chunks should contain the continuation of the display interrupt status chain, any remaining address blocks, and the closing `#endif` for `_dcn_3_6_0_SH_MASK_HEADER`.
- The matching `dcn_3_6_0_offset.h` is outside this chunk, so register addresses and base-index mapping cannot be verified here.
- The driver code that consumes these macros is outside this chunk, so read/write/clear semantics for status, ack, mask, and control fields are inferred from names only.
- The generator or authoritative hardware database is outside the repository view provided by this chunk; unusual gaps, aliases, and instance coverage cannot be independently justified here.
