## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated AMD DCN 3.1.4 register bitfield header. It contains C preprocessor constants for register field shifts and masks, not executable logic. The visible portion maps hardware register fields for DMCUB, MCIF writeback, MMHUBBUB, Azalia/HD-audio, DCHUBBUB, DC perfmon, SDPIF, VM context, power, reset, QoS, watermark, CRC, timeout, and debug/control blocks.

Important symbols are consistently named as:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The DMCUB section defines interrupt status/type bits, external interrupt metadata, secure-control fault clear bits, inbox/outbox base/size/read/write pointers, scratch registers, timers, GPINT data, soft reset, memory QoS, and memory power control. These constants are likely consumed by AMDGPU display microcontroller code when programming DMCUB mailbox rings, handling firmware interrupts, and clearing instruction/data/address faults.

The MCIF writeback and MMHUBBUB sections define buffer manager control/status, writeback buffer addresses, luma/chroma sizes, pitches, resolution, VMID, watermarks, SCLK/NB pstate controls, clock gating, soft reset, warmup, outstanding counters, and memory power state fields. These masks are ABI-relevant to display writeback and memory-hub programming: incorrect masks can program buffer ownership, physical addresses, power state, or watermark timing incorrectly.

The Azalia sections cover stream index/data pairs for streams `0` through `15`, endpoint and input-endpoint index/data windows, controller clock/power/DMA controls, CRC controls/results, codec root parameters, stream format/power-state fields, DTO control, channel counts, and audio port connectivity override fields. These integrate with display audio support and expose packed fields for HD-audio/DisplayPort audio register programming.

The DCHUBBUB sections are broad: SDPIF request/response status and VM physical-request controls; return-path memory power; CRC values; DCC statistics; compbuf/DET sizing and memory power modes; arbitration outstanding request limits, QoS forcing, DRAM state, watermark sets `A` through `D`, host VM throttling/status, global timer, surface check addresses, VTG controls, soft reset, clock gating, latency measurement, timeout detection, and FMON/debug controls. These symbols form the low-level contract used by display hubbub code to tune bandwidth, latency, memory residency, VM addressing, and diagnostics.

Dependencies are implicit: users of this header need matching register address definitions elsewhere, plus helper macros/functions that combine shift/mask values for read-modify-write operations. This file itself has no includes, types, functions, or runtime dependencies in the visible chunk.

Risks are typical for generated register headers: off-by-one shifts or stale masks silently corrupt hardware programming; duplicate-looking perfmon blocks (`DC_PERFMON3`, `4`, `5`) are intentional but easy to misapply; many fields use full-width `0xFFFFFFFFL`, so callers must avoid accidental signed/width conversions; status/clear/ack bits share registers and require careful write semantics. The chunk begins mid-definition (`000004L`) and ends mid-mask for `DCN_VM_CONTEXT10_PAGE_TABLE_BASE_ADDR_HI32`, so this is not a standalone parseable view.

Study notes: treat this as hardware ABI data, not business logic. Read it alongside the corresponding register offset header and AMD display programming code. Focus on recurring register families: DMCUB mailbox/interrupts, MCIF writeback buffers, hubbub arbitration/watermarks, Azalia audio windows, and VM context page-table fields.
