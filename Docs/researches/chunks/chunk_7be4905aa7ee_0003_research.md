# Chunk Research: chunk_7be4905aa7ee_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`  
Line range: 4722-7371

## Scope

This chunk is a generated AMD DCN 3.0.3 register shift/mask header slice. It contains preprocessor constants only: no functions, types, branches, loops, storage definitions, or executable statements. The constants expose bitfield positions (`__SHIFT`) and bitfield masks (`_MASK`) for display-core hardware registers used by downstream AMDGPU/DC register access code.

The requested range starts inside the `DMCUB_INTERRUPT_STATUS` register definition, after the `TIMER0` and `TIMER1` shift fields from the previous chunk, and ends inside `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK`, before that register's final stop-select mask in the next chunk. Within the range there are 2067 `#define` entries, mostly balanced as 1033 shifts and 1034 masks.

## APIs and Register Interfaces

The public interface is the macro namespace itself. Downstream code can combine these constants with register helper macros such as field extraction, field composition, or read-modify-write helpers defined elsewhere in the AMDGPU display driver.

Major register groups covered here:

- DMCUB status/control and mailbox fields: interrupt status/type, external interrupt status/context/ack, instruction/data fault addresses, security control, memory control, inbox/outbox base/size/read/write pointers, timer triggers/current/window, scratch registers 0-15, general-purpose interrupt data, low-power wake interrupt enable, memory power control, and processor id.
- MCIF writeback and MMHUBBUB fields: writeback buffer manager software control/status, per-buffer status/address/resolution fields for buffers 1-4, arbitration, SCLK/P-state/self-refresh, VMID, writeback watermarks, warmup configuration/control/base/region, memory power, clock control, soft reset, DMU interface error status, and client unit id.
- VGA/MCIF interface fields: MCIF control, write-combine control, and outstanding counters for phases 0-2.
- DC performance monitor fields: `DC_PERFMON3_*` for MMHUBBUB and `DC_PERFMON4_*` for DCHUBBUB, including counter control, counter state, monitor control, current-value interrupt/misc status, and high/low value registers.
- HDA/Azalia audio fields: codec endpoint index/data for endpoints 0-7, controller clock/DTO/DMA/RIRB/CORB controls, payload capabilities, CRC controls/results, audio memory power state, root codec parameters, channel/resync/power/reset/subsystem/control fields, GTC group offsets, stream index/data for streams 8-15, and input endpoint index/data for input endpoints 0-7.
- DCHUBBUB SDPIF, return path, arbitration, timing, CRC, clock, timeout, FMON, and VM request fields: security levels, memory power, DCC config, CRC controls/values, QoS/watermark controls for sets A-D, VTG controls, soft reset, DCFCLK/hubbub clock control, performance measurement controls, timeout interrupt status, fractional urgent bandwidth, frequency monitor controls, VM context/page table registers for contexts 0-15, default address, fault control/status, and fault address.
- HUBP0 start fields: surface format/address/tiling, primary and secondary viewport coordinates and dimensions for luma/chroma planes, request-size configuration, HUBP control/blank/timeout/underflow fields, HUBP clock control, VM page size config, and DCFCLK/DPPCLK measurement window controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Register comments identify the hardware register or address block.
2. Each register's field shifts are listed first.
3. The corresponding field masks follow.
4. Address block comments partition the macro namespace by hardware block.

The chunk's ordering matters for generated-header review and human navigation, but C preprocessing treats the resulting macro definitions as globally available after inclusion.

## State and Data

This chunk defines compile-time constants representing hardware bit layout, not mutable software state. The encoded hardware state categories include:

- DMCUB firmware/host communication state through inbox/outbox pointers, interrupt status/type bits, GPINT data, scratch registers, timers, and fault registers.
- Display memory and writeback state through MCIF writeback buffer slots, luma/chroma addresses, pitch, resolution, arbitration, P-state, self-refresh, and VMID fields.
- MMHUBBUB/DCHUBBUB power, clock, reset, watermark, QoS, CRC, timeout, and VM translation state.
- Audio controller and codec state through Azalia endpoint, stream, DMA, CRC, payload, power, and codec-parameter bitfields.
- HUBP0 plane-fetch state through surface format, tiling, viewport, request sizing, blank/disable/underflow/timeout, clock gating, and performance measurement fields.

Several fields are full 32-bit values with `0xFFFFFFFFL` masks, especially addresses, pointers, counters, scratch registers, and data payloads. Other fields are packed subfields that require the paired shift and mask constants to avoid corrupting neighboring hardware bits.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- Register address macros for these same register names are expected in companion AMD DCN generated headers, commonly `*_offset.h` or related register-list headers.
- Downstream register access code depends on the naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The include guard, file-level generation metadata, and the beginning/end of partially visible register definitions are outside this requested range.
- Hardware semantics are not described here; callers need AMD DCN/DMCUB/HUBBUB/HUBP/HDA programming knowledge or higher-level driver abstractions to know when fields are readable, writable, sticky, clear-on-write, or status-only.

The macro consumers are likely AMDGPU display/DC code paths that program firmware mailboxes, VM contexts, writeback buffers, audio, HUBBUB arbitration, HUBP plane fetch, and display performance counters. This header itself does not include or call those consumers.

## Risks and Edge Cases

- The chunk begins mid-register. `DMCUB_INTERRUPT_STATUS__DMCUB_TIMER0_INT_STAT__SHIFT` and `DMCUB_INTERRUPT_STATUS__DMCUB_TIMER1_INT_STAT__SHIFT` are at lines 4720-4721, immediately before the requested range, while their masks are inside this chunk. A line-range-only consumer will see an incomplete shift/mask pair for the first two status bits.
- The chunk ends mid-register. `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK__HUBP_PERFMON_STOP_SEL_DPPCLK_MASK` is at line 7372, immediately after the requested range, so the stop-select shift is visible but its mask is not.
- Because this is generated hardware data, a single wrong mask or shift can silently program an adjacent hardware bit. There is no local type safety, range checking, or compile-time validation tying a field's shift to its mask.
- Many names are highly repetitive across numbered contexts, buffers, streams, endpoints, and watermark sets. Manual edits or hand-written copies would be error-prone; regeneration from the authoritative register database is safer.
- Full-width masks such as `0xFFFFFFFFL` use a long integer suffix. On unusual C compilation models, signedness and width assumptions are inherited from the broader kernel build environment and helper macros.
- Status and clear fields are adjacent in several control registers, for example fault, timeout, underflow, CRC, memory power, and interrupt registers. Downstream read-modify-write code must preserve write-one-to-clear or sticky-status semantics defined outside this header.
- VM context registers are repeated for contexts 0-15. Any caller indexing contexts indirectly must map context number to the correct register name elsewhere; this header provides only explicit per-context constants.

## Unresolved Cross-Chunk References

- The start of `DMCUB_INTERRUPT_STATUS` is outside this chunk, including the register comment and two timer status shifts.
- The rest of `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK` continues after line 7371, at least with the stop-select mask.
- Address-block context before line 4722 likely identifies the DMCUB block containing the initial DMCUB registers; only later address-block comments are visible in this chunk.
- Register offsets, base addresses, instance numbering, and any generated `SRI`, `REG_FIELD`, or `REG_SET` helper tables are not present in this line range.
- Higher-level semantics for DMCUB mailbox protocol, MCIF writeback buffer ownership, MMHUBBUB/DCHUBBUB watermark programming, HDA/Azalia codec handling, VM fault decoding, and HUBP0 plane programming require other chunks or source files.
