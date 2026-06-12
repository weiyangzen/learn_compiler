# Chunk Research: chunk_fa51c0cd8ce3_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 54451-57009

## Scope

This chunk is a generated-style slice of the DCN 2.0 register shift/mask header. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by AMDGPU display code when programming DCN registers through register helper macros. There are no functions, structs, enums, storage objects, branches, includes, or compile-time conditionals in this range.

The range contains 2,105 `#define` lines: 1,053 shift definitions and 1,052 mask definitions. The one-count mismatch is caused by the chunk ending after the first `__SHIFT` of `CM4_CM_SHAPER_RAMB_REGION_24_25`; the remaining shifts and masks for that register continue after line 57009.

The chunk starts in the DMCUB register group immediately after external interrupt definitions, covers MCIF writeback instance 2, XFC pipe instances 0-5 plus global XFC controls, DPP4 top/CNVC/cursor/scaler blocks, and most of the DPP4 color-management block. It ends mid-table in the CM4 shaper RAMB region definitions.

## APIs And Data Defined

The exported API is a macro naming convention used by AMD display register access layers:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field inside a memory-mapped register.
- `<REGISTER>__<FIELD>_MASK`: field mask before shifting or extraction.

Major register families visible in this chunk:

- DMCUB firmware/control fields: instruction/data fault addresses, security control, memory QoS/space control, inbox/outbox base/size/read/write pointers, timer triggers/current/window, scratch registers 0-15, DMCUB enable/reset/light-sleep/traceport control, GPINT data registers, undefined-address fault address, low-power wake interrupt enable, memory power control/status fields, and processor ID.
- `MCIF_WB2` writeback buffer manager fields: software enable/lock/interrupt/VMID/fence controls, current line/status, pitch, four buffer status/status2 registers, arbitration and SCLK-change controls, debug index/data, Y/C buffer addresses and offsets for buffers 1-4, VCE watermark/control, NB P-state watermark/control, clock gating, warm-up/self-refresh, multi-level QoS, luma/chroma buffer sizes, high address words, and per-buffer resolution.
- `XFCP0` through `XFCP5` per-pipe XFC fields: enable, read/write urgent watermarks, request limit, destination selection, source selection, XBUF write base addresses, XBUF configuration, and XBUF size.
- Global XFC fields: memory power control, write surface/configuration controls, IO backpressure release timer, GPU request/throttle/control fields, VM control/init base/init pixel value, four GPU base-address registers, and XFC monitor control/timer/stat counters.
- DPP4 top fields: DPP control, soft reset, CRC values/control, and host read control.
- CNVC CFG4 fields: surface pixel format, format expansion/reduction controls, alpha controls, component bit-depth control, FP bias/scale values, color-keyer control and per-channel key values, and alpha two-bit LUT entries.
- CNVC CUR4 fields: cursor enable/type/mode/2x magnitude, pitch, line-per-chunk, urgent control, color registers, and cursor FP scale/bias.
- DSCL4 fields: scaler coefficient RAM selection/data, scaler mode and taps, scaler/DSCL control, two-tap/alpha enable, manual replication, horizontal and vertical filter ratios/init values for luma and chroma, black offset, update/autocal, overscan, OTG blanking, RECOUT/MPC sizes, line-buffer format and memory control/status, memory power control/status, and output-buffer controls.
- CM4 color-management fields: global CM control, input CSC matrices and bias matrices, gamut remap matrices and bias matrices, bias registers, degamma control/LUT/index/write-enable, degamma RAM A/B start/slope/end/region tables, blend gamma control/LUT/index/write-enable, blend gamma RAM A/B tables, HDR multiplier coefficient, CM memory power control/status, dealpha and coefficient-format controls, shaper control/offset/scale/LUT/write-enable, shaper RAM A table, and the visible start of shaper RAM B table.

Many fields are repeated by color channel (`R`, `G`, `B`), RAM bank (`RAMA`, `RAMB`), pipe instance (`XFCP0`-`XFCP5`), buffer number (`BUF_1`-`BUF_4`), or gamma/shaper region pair (`REGION_0_1`, `REGION_2_3`, and so on). These repetitions are part of the public macro API: consumer code forms field descriptors by exact macro names.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish the active DMCUB block.
2. Define the `dce_dc_mmhubbub_mcif_wb2_dispdec` writeback block.
3. Define six `dce_dc_mmhubbub_xfcpN_dispdec` pipe blocks.
4. Define global `dce_dc_mmhubbub_xfc_dispdec` controls and monitors.
5. Define DPP4 top, CNVC CFG4, CNVC CUR4, DSCL4, and CM4 field metadata.
6. Stop inside the CM4 shaper RAMB region table.

Runtime sequencing is implemented by the display, DMUB, writeback, scaler, cursor, and color-management code that includes this generated header and passes these field macros into register read/modify/write helpers.

## State And Data Effects

This chunk has no direct side effects. It does not read or write MMIO registers, allocate memory, mutate driver state, or take locks.

The macros indirectly affect hardware state when used by consumer code. Incorrect shifts or masks here would cause register helper macros to preserve, set, clear, or extract the wrong bits. The affected state surface includes DMCUB boot/reset/security/mailbox state, writeback buffer manager state, XFC compression/buffer/GPU backpressure behavior, DPP4 reset/CRC/readback state, CNVC format/cursor state, DSCL4 scaling and memory power state, and CM4 color transforms and LUT programming.

Some fields are especially state-sensitive:

- Acknowledge/clear/interrupt-enable fields such as DMCUB fault clears, MCIF writeback interrupt ack/enables, and XFC monitor reset/clear fields may have write-one-to-clear or edge-triggered semantics in hardware, but this header only supplies bit layout.
- Pointer, base-address, high-address, size, pitch, resolution, and VMID fields are consumed as memory addressing metadata; wrong masks can produce out-of-bounds or stale writeback/XBUF accesses.
- LUT index/data/write-enable fields for degamma, blend gamma, and shaper programming depend on strict programming order in consumers. This chunk defines only the bit packing, not the required sequence.
- Memory power control/status fields for DMCUB, XFC, DSCL4, and CM4 expose low-power state machines; consumers must handle polling, gating, and reset ordering outside this file.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`, supplies register addresses for these field definitions. This shift/mask header is not sufficient for MMIO access by itself.
- AMDGPU display register helper macros such as `REG_GET`, `REG_UPDATE`, and generated `*_SF`/`*_SR` tables depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- DMUB code uses DMCUB fields such as `DMCUB_SEC_CNTL__DMCUB_SEC_RESET`, `DMCUB_SEC_CNTL__DMCUB_MEM_UNIT_ID`, and `DMCUB_SEC_CNTL__DMCUB_SEC_RESET_STATUS` through ASIC-specific register tables.
- Display writeback code depends on the `MCIF_WB2` fields alongside sibling MCIF_WB instances outside this chunk.
- XFC programming depends on per-pipe `XFCP0`-`XFCP5` fields and global `MMHUBBUB_XFC_*` fields being consistent with DCN 2.0 hubbub/XFC hardware.
- DPP4 plane programming depends on the CNVC, cursor, DSCL, and CM field definitions matching the corresponding DPP instance address map.
- Hardware register database generation is an external dependency. The local source shows generated names and values, but it does not prove the values match silicon documentation.

## Risks And Invariants

- Boundary risk: line 54451 starts after `DMCUB_EXT_INTERRUPT_*` definitions. The DMCUB block is not self-contained in this chunk, so interrupt status/context/ack fields must be resolved from the previous chunk.
- Boundary risk: line 57009 ends after only `CM4_CM_SHAPER_RAMB_REGION_24_25__CM_SHAPER_RAMB_EXP_REGION24_LUT_OFFSET__SHIFT`. The remaining fields for regions 24/25 and later shaper RAMB regions are outside this chunk.
- Every complete field should have both a `__SHIFT` and `_MASK` definition with matching register and field names. The visible mismatch of 1,053 shifts to 1,052 masks is expected from the trailing split, but any mismatch inside the chunk would be a generated-header defect.
- Field masks must align with their shifts. Multi-bit fields such as VMID, watermarks, sizes, line counters, matrix coefficients, LUT offsets, and region segment counts depend on exact width preservation.
- The macro namespace is global after inclusion. Mixing incompatible ASIC-family shift/mask headers in one translation unit can create duplicate macro names or bind code to the wrong field layout.
- The repeated per-instance and per-region tables are easy to audit visually but hard to validate manually; generation or copy errors can affect only one pipe, one buffer, one channel, or one gamma segment pair.
- Status fields and control fields share the same register groups. Consumer code must know which fields are read-only, write-only, sticky, write-one-to-clear, or self-clearing from hardware docs or driver logic; this chunk does not encode access type.
- The DPP4 suffix implies instance-specific plane programming. Consumers must not reuse these field macros with offsets from a different DPP instance unless the register layout is identical and intentionally aliased by the register tables.
- LUT programming fields for degamma, blend gamma, and shaper are tightly coupled to adjacent region tables. A correct mask in this chunk can still be unsafe if paired with an index/data sequencing bug in consumer code.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier register families, and earlier DMCUB external interrupt fields are before this range.
- `DMCUB_EXT_INTERRUPT_STATUS`, `DMCUB_EXT_INTERRUPT_CTXID`, and `DMCUB_EXT_INTERRUPT_ACK` immediately precede this chunk and are part of the same DMCUB functional area.
- Offset definitions for every visible register are in `dcn_2_0_0_offset.h`, not in this chunk.
- Sibling MCIF writeback instances before or after `MCIF_WB2` are outside this range; this chunk alone cannot confirm whether `WB0`, `WB1`, or later instances have identical field layouts.
- Sibling DPP instances outside `DPP4` are outside this range; this chunk alone cannot confirm layout identity for `DPP0`-`DPP3` or later DPP blocks.
- The rest of `CM4_CM_SHAPER_RAMB_REGION_24_25` and following shaper RAMB region definitions continue after line 57009.
- Actual register programming sequences, wait loops, locking, reset dependencies, and error handling are in consumer driver code and hardware documentation, not in this macro-only slice.
