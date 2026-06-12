# Chunk Research: chunk_f39e1af67bb6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 2469-4984

## Overview

This chunk is a generated AMDGPU GC 10.3.0 register-offset header fragment. It contains C preprocessor constants only: `#define` entries for `mm*` register offsets and matching `*_BASE_IDX` entries, plus `// addressBlock` comments that group registers by hardware decoder block. There are no functions, structs, enums, executable statements, or conditional branches in the requested line range.

The chunk starts in the tail of the preceding PA/SC block: line 2469 is only `mmPA_SC_BINNER_EVENT_CNTL_3_BASE_IDX`, while the paired offset macro is in the previous chunk. It then covers PA/SC binner and FIFO registers, SQ/SQC/LDS, shader SPI/SX/TD/TA/GDS/RB/GCEA/RMI/GCR/UTCL1/GCVM/GCMC/TCP/TCI/SH, CP command processor, SPI pipe arbitration/debug, and the beginning of the CP HQD block. It ends at `mmCP_HQD_DEQUEUE_REQUEST` on line 4984; that register's `_BASE_IDX` pair is on line 4985 outside this chunk.

## APIs

The exported API is the set of symbolic register-offset macros used by AMDGPU register access helpers such as `SOC15_REG_OFFSET()`, `RREG32_SOC15()`, `WREG32_SOC15()`, and RLC/KFD variants. Every visible non-boundary register macro expands to a hexadecimal register offset, and each normal entry is paired with a `*_BASE_IDX` macro expanding to `0`.

Important visible macro groups:

- Tail PA/SC/PH block, lines 2469-2511: binner timeout/perf controls, PA/SC enhancement and override registers, PH FIFO/enhance registers, sideband delays, DSM control, and tile steering override. This chunk starts with only the `_BASE_IDX` half of `mmPA_SC_BINNER_EVENT_CNTL_3`.
- `gc_sqdec`, lines 2514-2663, base address `0x8c00`: 74 SQ/SQC/LDS registers from `mmSQ_CONFIG` through SQC I-cache/D-cache UTCL0 controls/status. Families include shader memory bases/config, SQ watchdog/watchpoint registers, thread trace buffers/status/counters, indirect SQ index/data, load-balance counters, EDC/FUE counters, and UTCL0 cache controls.
- `gc_shsdec`, lines 2666-2795, base `0x9000`: 64 shader/SPI/SX registers, including SPI wave/config/EDC controls, wave lifetime limit/status registers, load-balance and WGP masks, GDS credits, export/scoreboard buffer sizes, active wave counts, and P0/P1 trap screen addresses and GPR minima.
- `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec`, lines 2798-2951: texture/TA status and scratch registers, GDS config/fault/EDC/DSM registers, and DB/CB/GB render-backend controls such as stutter controls, cache controls, backend maps, redundancy, and user backend-disable registers.
- `gc_gceadec2`, `gc_spipdec2`, `gc_gceadec3`, and `gc_rmi_rmidec`, lines 2954-3061: GCEA miscellaneous/latency/DSM/GL2C/probe/error controls, SPI PQEV/export throttle controls, a GCEA RRET memory reserve register, and RMI general status, xbar, UTCL1, scoreboard, clock, spare, and redundancy registers.
- `gc_dbgu_gfx_dbgudec`, lines 3064-3065: address block marker only; no register macros are visible in this chunk for this block.
- `gc_pmmdec` and `gc_utcl1dec`, lines 3068-3095: GCR/PMM command/status/PIO controls and UTCL1 controls/status.
- `gc_gcvml2pfdec`, lines 3098-3175: 38 GCVM L2 PF registers covering L2 control/status, dummy and real protection fault reporting/default addresses, identity apertures, parity/IH logging, GCR control, walker throttling, and PTE-cache dump controls.
- `gc_gcvml2vcdec`, lines 3178-3619: 220 GCVM virtual-context registers. This is the largest VM table in the chunk and includes context 0-15 controls, invalidate engine 0-17 sem/request/ack registers, per-engine invalidate address ranges, context 0-15 page table base/start/end address pairs, and per-PFVF PTE-cache fragment-size registers.
- `gc_gcvmsharedpfdec` and `gc_gcvmsharedvcdec`, lines 3622-3693: shared VM/NB/GCMC registers for MMIO aperture limits, top-of-DRAM, FB/system aperture defaults, steering, virtualization reset requests, memory power, cacheable/local HBM ranges, XGMI LFB, FB noalloc, harvest bypass groups, FB/AGP/system aperture locations, and MX L1 TLB control.
- `gc_gceadec` and `gc_tcdec`, lines 3696-3809: DRAM and IO GCEA client/group/VC maps, priority aging/queueing/fixed/urgency/quantum controls, plus TCP invalidate/status/EDC and TCI status/control.
- `gc_shdec`, lines 3812-4335: 261 shader and compute user-SGPR/programming registers. It covers PS, VS, GS/ES, HS/LS shader program resources, checksums, program address pairs, user-data slots 0-31, request controls, user accumulators, compute dispatch dimensions/start/thread counts, compute program addresses/resources/VMID/limits, static thread management aliases, dispatch IDs, checksums, relaunch/wave restore, compute user data 0-15, and reserved SH registers.
- `gc_cppdec`, lines 4338-4835: 248 CP/CPC/CPG/CPF registers, including EOP wait, interrupt/status/PASID/error, UTCL1 controls/errors/status, ring buffer base/control/read/write pointers, ring priority aliases, process quantum, doorbell ranges/clear, ME/MEC pipe interrupt status and priorities, microcode program counter/intr routine starts, context/VMID/preemption/suspend state, GFX HPD/HQD/CE queue controls, CP DMA watch registers, JT status, fetcher/source, timestamp offsets, soft reset, and CPC GFX control.
- `gc_spipdec`, lines 4838-4921: 41 SPI arbitration, pipe percentage, debug/trap, compute queue reset, CU resource reservation/enables, context save, feature, and shader resource limit controls.
- `gc_cpphqddec`, lines 4924-4984: first 30 CP HQD/PQ/IB/IQ registers from `mmCP_HPD_MES_ROQ_OFFSETS` through `mmCP_HQD_DEQUEUE_REQUEST`. The chunk stops before the `_BASE_IDX` for the final macro and before the remainder of the HQD block.

Intentional shared offsets are visible. Examples include `mmSQ_WREXEC_EXEC_HI` and `mmSQ_WREXEC_EXEC_LO` both at `0x1151`; compute destination/static thread management aliases at `0x1bb6`, `0x1bb7`, `0x1bb9`, and `0x1bba`; CP ring aliases such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`; CPC/CP DDID aliases at `0x1e6b`-`0x1e6d`; `mmCP_RB0_ACTIVE`/`mmCP_RB_ACTIVE`; `mmCPG_RCIU_CAM_DATA` phase aliases at `0x1f45`; and `mmCP_HPD_MES_ROQ_OFFSETS`/`mmCP_HPD_ROQ_OFFSETS` at `0x1fa4`.

## Control Flow

There is no runtime control flow. The only ordering is declaration order, which follows the generated GC 10.3.0 register map:

1. Finish the visible suffix of a PA/SC block.
2. Emit address-block sections in increasing register-offset order, starting with `gc_sqdec` and ending inside `gc_cpphqddec`.
3. Within repeated hardware families, emit contiguous numeric tables such as context 0-15 VM controls, invalidate engine 0-17 sem/request/ack/address ranges, shader user-data slots 0-31, and CP ring/HQD queue register groups.
4. Pair most offset macros with immediate `*_BASE_IDX` macros.

Executable behavior is in consumers that include this header and pass these constants to register access macros. This file fragment only provides compile-time numeric constants.

## State

The chunk represents hardware address state, not C storage. Each `mm*` macro names a GC hardware register offset, and each `_BASE_IDX` macro names the SOC15 base-index selector for that register. In this visible range all `_BASE_IDX` values are `0`.

Major hardware state represented by names in this chunk:

- PA/SC binner, packetizer, sideband, FIFO, enhancement, DSM, and tile steering state.
- SQ/SQC/LDS shader core configuration, memory apertures, watchpoints, thread tracing, indirect SQ access, counters, EDC, and instruction/data cache UTCL0 state.
- SPI wave scheduling, lifetime accounting, WGP masks, shader export/scoreboard buffering, trap screen registers, arbitration, compute queue reset, and CU resource reservation.
- Texture, GDS, DB/CB/RB, TCP/TCI, RMI, GCEA, GCR, PMM, and UTCL1 status/control state.
- GCVM L2 and GCMC virtual memory state for context control, page-table address windows, invalidate engines, protection fault reporting, dummy page faults, aperture defaults, FB/AGP ranges, XGMI LFB, and TLB control.
- Shader stage programming state for PS, VS, GS/ES, HS/LS, and compute: program address pairs, resource registers, user data, accumulators, dispatch dimensions, dispatch packet/scratch address, VMID, and resource limits.
- Command processor state for CP rings, doorbells, interrupts, priorities, VMID reset/preempt, suspend/resume, DDID tracking, GFX HQD/CE queue descriptors, DMA watches, timestamps, soft reset, and HQD/PQ/IB/IQ queue controls.

The repeated table structure is itself meaningful state: some consumers compute strides from neighboring register macros, for example VM context distance from `mmGCVM_CONTEXT1_CNTL - mmGCVM_CONTEXT0_CNTL`. Alias macros with the same numeric offset should be treated as intentional alternative names for the same hardware address, not as duplicate-definition bugs.

## Dependencies

This chunk depends on the rest of `gc_10_3_0_offset.h` for the include guard, license header, earlier address blocks, the beginning of the PA/SC register pair split at line 2469, and the continuation of the CP HQD block after line 4984. Lines 2469-4984 are not a standalone header.

The companion headers `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h` and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h` provide field masks/shifts and default values for the same generated register map. Offset macros here identify registers; mask/default macros elsewhere interpret or initialize fields inside those registers.

Visible consumers in this tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, which includes this offset header with the matching mask/default headers and uses `mmGCVM_CONTEXT0_CNTL`, `mmGCVM_CONTEXT1_CNTL`, and related GCVM offsets for VM context programming and saved state.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`, which uses macros such as `mmSQ_CONFIG` and `mmCP_HQD_DEQUEUE_REQUEST` for golden settings, queue dequeue, and GFX/compute setup paths.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, which includes this header and writes `mmCP_HQD_DEQUEUE_REQUEST` for KFD queue control.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`, which include the GC 10.3.0 offset/mask headers for ASIC-specific register access.

Sibling generated headers such as `gc_10_1_0_offset.h`, `gc_9_0_offset.h`, and `gc_9_2_1_offset.h` define similar symbolic registers at different offsets for other ASIC versions. Consumers must include the header that matches the active IP version.

## Risks

- A wrong numeric offset can make low-level driver code read or write an unrelated hardware register. In this chunk, affected areas include VM translation, shader dispatch, command queues, doorbells, traps, cache invalidation, protection faults, and render/backend controls.
- Boundary splits are easy to misread. Line 2469 is an orphan `_BASE_IDX` from the previous register definition, and line 4984 is an offset macro whose `_BASE_IDX` is outside the requested range.
- Several offsets are intentionally shared by aliases. Tools that enforce one-name-per-offset would incorrectly flag valid generated aliases; tools that assume alias names are interchangeable may miss semantic differences between old/new naming or phase-specific names.
- Repeated generated families are vulnerable to copy/generator drift: context 0-15, invalidate engines 0-17, shader user-data slots 0-31, CP ring aliases, and CU reserve/enables differ only by small numeric suffixes.
- The chunk contains sparse offset ranges and address-block base comments. Consumers must use the provided symbolic constants rather than assuming contiguous MMIO coverage or deriving addresses solely from comment base addresses.
- All `_BASE_IDX` values in this range are `0`; code that hardcodes this from the visible chunk may be wrong for other GC headers or other IP blocks.
- Field interpretation is absent here. Writing a register offset with masks from the wrong `_sh_mask.h` version can compile but program invalid bits.
- Generated headers should normally be regenerated from the hardware register database. Manual edits risk divergence from mask/default headers and from firmware or register-list expectations.

## Unresolved Cross-Chunk References

- The matching offset macro for `mmPA_SC_BINNER_EVENT_CNTL_3_BASE_IDX` is before line 2469, so the complete PA/SC binner event-control sequence requires the previous chunk.
- Address-block context before the tail PA/SC definitions is outside this range; the visible PA/SC suffix has no local `addressBlock` marker in this chunk.
- `mmCP_HQD_DEQUEUE_REQUEST_BASE_IDX` is on line 4985, immediately after the requested range, and the rest of the `gc_cpphqddec` HQD block continues in the next chunk.
- Include guard, header-level comments, and earlier GC 10.3.0 blocks such as SDMA and earlier PA/SC registers are outside this range.
- Companion shift/mask/default definitions for these offsets are outside this chunk in `gc_10_3_0_sh_mask.h` and `gc_10_3_0_default.h`.
- Consumer-side control flow is outside this header. The chunk reveals register names and grouping, but not the exact sequencing used by GFX, KFD, VM hub, SDMA, or SMU code when programming these registers.
