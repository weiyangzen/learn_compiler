# Chunk Research: chunk_bef6606d3076_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: 2560-5108

## Scope

This chunk is part of a generated AMD GPU register bitfield mask header for GC 12.0.0. It contains C preprocessor constants only: no functions, types, storage definitions, conditionals, or executable statements are introduced in this line range.

The visible API surface is a dense set of `#define` macros naming register fields as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Driver code can use these constants to compose, extract, or test bitfields for SDMA registers. The range begins inside the `SDMA0_QUEUE7_IB_OFFSET` definition and ends inside the `SDMA1_QUEUE5_MIDCMD_DATA0` definition.

## API Surface

The chunk defines 2,127 macros in the visible range. The constants describe shifts and masks for SDMA0 queue 7 tail fields, SDMA0 virtualization/performance/power control blocks, SDMA1 global/control/status blocks, and SDMA1 queue blocks through queue 5 startup.

Major API groups visible here:

- `SDMA0_QUEUE7_*`: queue 7 indirect buffer, doorbell, context-save-area, scheduling, AQL, preemption, context switch, mid-command, MQD, dequeue, and context status fields.
- `SDMA0_VM_*`, `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`: SDMA0 VM context address/control and virtual function reset/function-id masks.
- `SDMA0_MCU_*`, `SDMA0_IC_*`: SDMA0 microcontroller control and instruction cache base/control/operation fields.
- `SDMA0_PERFCNT_*`, `SDMA0_PERFCOUNTER*`: SDMA0 performance counter configuration, selection, result control, and counter-value fields.
- `GFX_ICG_SDMA0_CTRL`: power/clock-gating control masks for SDMA0-related graphics idle clock gating.
- `SDMA1_*`: SDMA1 decoder/global register fields, including microcode revision, timestamps, power/control, cache, program/status, HBM page config, freeze/process quantum/watchdog, queue status/reset, EDC, version/id, atomic control/preop, DCC, UTCL1 controls/status/invalidation/XNACK, relaxed ordering LUT, chicken bits, error logs, AQL status, TLB invalidation/GCR, interrupt status, invalid address logging, clock gating, scratch RAM, timestamp control, CE, and FED status.
- `SDMA1_QUEUE0_*` through `SDMA1_QUEUE4_*`: complete visible queue register mask families for ring buffer control/base/read/write pointers, indirect buffer control/state, doorbells, CSA address, scheduling, sub-remain, preempt, AQL, context-switch status, mid-command data, MQD, dequeue, and context status.
- `SDMA1_QUEUE5_*`: begins queue 5 with ring buffer, IB, doorbell, CSA, scheduling, AQL, context-switch, and `MIDCMD_DATA0` fields. Queue 5 is incomplete in this chunk.

Most register groups follow the paired macro pattern:

- `__SHIFT` stores the bit offset as a hexadecimal integer literal.
- `_MASK` stores the bit mask as a hexadecimal integer literal with `L` suffix.

Examples of repeated field idioms in this chunk:

- 32-bit address/offset fields often use mask `0xFFFFFFFFL`.
- Low address fields that require alignment use shift `0x2` and mask `0xFFFFFFFCL`.
- Queue doorbell enable/captured fields use masks `0x10000000L` and `0x40000000L`.
- Queue AQL control fields expose enable, packet size, packet step, mid-command preemption, data restore, and overlap bits.
- Queue context status fields expose selected/use-IB/idle/expired/exception/context-switch/VF/privilege/preempt/RPTR/WPTR status fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual:

1. Completion of the `SDMA0_QUEUE7` queue register mask sequence.
2. SDMA0 address blocks for HYP decode, PSP decode, performance select/data decode, and power decode.
3. Entry into the `gc_gfx_cpwd_sdma0_sdmadec:1` address block, which introduces SDMA1 masks.
4. SDMA1 global/control/status register masks.
5. SDMA1 queue register mask families for queues 0 through 4 and the start of queue 5.

Consumers impose control flow elsewhere by reading/writing hardware registers using these shift and mask constants. This header slice itself does not validate values, sequence register access, or enforce dependencies among fields.

## State Model

The state represented here is hardware register state, not C program state.

- Queue state includes ring buffer enable/size, read/write pointers, pointer writeback, polling addresses, IB base/offset/size, doorbell state, CSA address, scheduling identifiers, AQL behavior, preemption, mid-command data, MQD base/control, dequeue request, and context status.
- SDMA1 engine state includes global control, power, cache behavior, microcode/program state, status/error reporting, UTCL1 translation/cache status, XNACK/invalidation state, relaxed ordering, DCC, atomic controls, queue resets, scratch RAM, and clock-gating/FED/CE status.
- Error and fault-related observable state appears in masks such as queue context-switch exceptions, `SDMA1_ERROR_LOG`, IOV violation logs, invalid address source/address, UTCL1 page/status fields, and doorbell log fields.
- Virtualization-related state is visible through `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`, `SDMA1_GPU_IOV_VIOLATION_LOG*`, queue `VF_STATUS`, and VMID fields.

Because these are raw bit definitions, higher-level invariants such as "write base address before enabling a ring" or "clear reset before scheduling" are not encoded in this file.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- It assumes all macros are consumed through inclusion of `gc_12_0_0_sh_mask.h` by AMDGPU DRM source files or companion generated headers.
- Register address macros are likely defined in sibling `*_offset.h` headers; this chunk only provides field masks/shifts, not register addresses.
- The macro names encode hardware block names and register field names from AMD register databases. Correctness depends on the generation source staying synchronized with GC 12.0.0 hardware.
- The queue families depend on repeated naming consistency across SDMA instances and queue numbers. Driver code can derive parallel behavior by substituting queue or engine prefixes only if those parallel definitions remain identical where expected.

No local include directives or external symbols are visible in this chunk.

## Risks

- Boundary risk: line 2560 is a mask for `SDMA0_QUEUE7_IB_OFFSET`, but its comment and matching shift macro appear just before this chunk. A report or merger that treats the chunk as self-contained could miss that this first line belongs to a split register field pair.
- Boundary risk: line 5108 ends after `SDMA1_QUEUE5_MIDCMD_DATA0__DATA0_MASK`; the rest of the queue 5 mid-command data, wait threshold, MQD, dequeue, and context status definitions continue in the next chunk.
- Generated-header risk: hand-editing individual masks is dangerous because macros are mechanically patterned and consumed by low-level hardware programming paths.
- Silent compile risk: a wrong shift/mask value can compile cleanly while corrupting hardware register programming at runtime.
- Name-collision risk: macros are global preprocessor names. Any duplicate or inconsistent generated macro elsewhere would not have namespace protection.
- Type-width risk: masks use `L`-suffixed constants. Consumers must avoid unintended sign/width conversions when combining with narrower or wider integer types.
- Repetition risk: queue blocks are highly repetitive. Copy-generation mistakes are easy to miss in review, especially for queue number prefixes, address alignment masks, and exception/status masks.

## Unresolved Cross-Chunk References

- Previous chunk: the opening `SDMA0_QUEUE7_IB_OFFSET` register is split; its comment and `__SHIFT` macro precede line 2560.
- Previous chunk: earlier `SDMA0_QUEUE7` ring buffer base/read/write pointer and IB control definitions precede this chunk and are needed for a full queue 7 summary.
- Next chunk: `SDMA1_QUEUE5` is incomplete here. Definitions after `MIDCMD_DATA0` continue with the rest of queue 5 mid-command data and likely the remaining queue 5 control/status fields.
- Later chunks likely continue SDMA1 queue families for additional queues and other GC register blocks; this chunk alone should not be used to infer the complete SDMA1 queue count.
- Whole-file context is needed to map these mask macros to corresponding offset macros and to determine whether include guards, generation metadata, or naming aliases exist outside this chunk.
