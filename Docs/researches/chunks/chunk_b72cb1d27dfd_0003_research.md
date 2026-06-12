# Chunk Research: chunk_b72cb1d27dfd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 5109-7584

## Scope

This chunk is a generated AMD GC 12.0.0 shader-mask header segment. It contains preprocessor constants only: each hardware register field is represented by a `__SHIFT` macro and a corresponding `_MASK` macro. There are no functions, structs, enums, storage definitions, runtime branches, or local side effects in this range.

The range contains 2,156 `#define` entries under 293 register comments. It starts in the middle of the `SDMA1_QUEUE5` register group, covers complete `SDMA1_QUEUE6` and `SDMA1_QUEUE7` queue field sets, then continues through SDMA1 hyper/perf/power blocks, GRBM, CP, PA, and the beginning of SH compute dispatch definitions. Address block markers visible in this chunk are:

- `gc_gfx_cpwd_sdma0_sdmahypdec:1`
- `gc_gfx_cpwd_sdma0_sdmapspdec:1`
- `gc_gfx_cpwd_sdma0_sdmaperfsdec:1`
- `gc_gfx_cpwd_sdma0_sdmaperfddec:1`
- `gc_gfx_cpwd_sdma0_sdmapwrdec:1`
- `gc_gfx_cpwd_cpwd_grbmdec`
- `gc_gfx_cpwd_cpwd_cpdec`
- `gc_gfx_cpwd_cpwd_padec`
- `gc_gfx_cpwd_cpwd_shdec`

## APIs And Exports

The exported API surface is the macro namespace for GC 12.0.0 register field manipulation. Consumers include AMDGPU/KFD v12 code that includes `gc/gc_12_0_0_sh_mask.h` and pairs these masks with register offsets from adjacent `*_offset.h` headers. The macros are intended for idioms such as masking status bits, assembling register values, and decoding bitfields read from MMIO registers.

Major macro families in this chunk:

- `SDMA1_QUEUE5_*`: tail of queue 5 mid-command data and queue management fields. The range includes `MIDCMD_DATA1` through `MIDCMD_DATA10`, wait threshold, MQD base/control, dequeue request, and context status masks.
- `SDMA1_QUEUE6_*` and `SDMA1_QUEUE7_*`: complete queue control field sets for ring buffer control, base addresses, read/write pointers, indirect buffer control and base/size, doorbell state/log/offset, CSA address, scheduling, AQL control, minor pointer update, context-switch exception status, mid-command save/restore data, MQD base/control, dequeue request, and context status.
- `SDMA1_VM_*`, `SDMA1_ACTIVE_FCN_ID`, `SDMA1_VIRT_RESET_REQ`, `SDMA1_VM_CNTL`, `SDMA1_MCU_CNTL`, and `SDMA1_IC_*`: virtualized SDMA1 context, reset, MCU, and instruction-cache-related fields.
- `SDMA1_PERFCNT_*` and `SDMA1_PERFCOUNTER*`: SDMA1 performance counter selection, mode, trigger, enable/clear, result, and low/high counter readback masks.
- `GFX_ICG_SDMA1_CTRL`: clock-gating override and hysteresis fields for SDMA1 subblocks.
- `GRBM_*`: graphics register bus manager control/status/error/interrupt/trap/reset/fence/scratch fields.
- `CP_*`: command processor CPC/CPF/PFP/ME status, busy, stalled, free-count, ring/ROQ/STQ/MEQ, command debug, interrupt debug, preemption, and privilege violation fields.
- `VGT_*`, `IA_UTCL1_*`, `WD_UTCL1_*`, `GE_*`, `GFX_PIPE_CONTROL`, and related PA/GE fields: primitive/geometry frontend, UTCL1 fault/status/control, and pipeline status/control masks.
- `COMPUTE_*`: beginning of compute shader dispatch setup fields, including dispatch initiator, dimensions, start coordinates, per-axis thread counts, program address, dispatch packet/scratch addresses, program resources, VMID, resource limits, CU destination/static thread management for SE0-SE3, temporary ring sizing, restart coordinates, tracing, dispatch IDs, and the start of request-control fields.

The macros use literal suffixes such as `L` and, in a few places, `UL`. Users should treat these values as 32-bit register masks even though the C type of the literal may vary by platform ABI.

## Control Flow

There is no executable control flow in this chunk. The meaningful flow is declarative and hardware-order oriented:

1. The chunk completes the tail of the `SDMA1_QUEUE5` definition group.
2. It repeats the same queue register schema for `SDMA1_QUEUE6` and `SDMA1_QUEUE7`, preserving field layouts across queues.
3. It transitions into SDMA1 global/virtualization/performance/power controls.
4. It transitions to global graphics manager (`GRBM`) status and control masks.
5. It transitions to command processor (`CP`) debug/status/ring queue masks.
6. It transitions to primitive assembler / geometry frontend (`PA`/`GE`/`VGT`/`IA_UTCL1`) masks.
7. It begins shader-dispatch (`SH`) compute state masks and stops part-way through `COMPUTE_REQ_CTRL`.

Runtime control flow lives in source files that include this header. In those users, these constants determine which bits are read, written, or polled. For example, `GRBM_STATUS__GUI_ACTIVE_MASK` is directly referenced by `gfx_v12_0.c` to test graphics activity.

## State Model

The state represented here is hardware register state, not software-owned memory. Important state domains visible in this chunk include:

- SDMA queue state: ring enablement, ring size, VMID, privilege, write-pointer polling, read-pointer writeback, indirect buffer position, doorbell capture/error state, context-switch/preemption state, queue exceptions, MQD base address, and dequeue requests.
- SDMA global state: VM context limits, active function id, virtual reset request, VM control, MCU controls, instruction-cache base/control/op fields, SDMA performance counter configuration/results, and SDMA clock-gating overrides.
- GRBM state: global graphics busy/clean/pending status, per-shader-engine status for SE0-SE3, soft reset bits for CP/RLC/GFX/SDMA blocks, read/write error attribution, interrupt enables, traps, DSM bypass, fence ranges, invalid pipe, scratch registers, and interface controls.
- CP state: CPC/CPF/CPG/PFP/ME busy and stalled indicators, queue free counts, command dump registers, ring and ROQ/STQ/MEQ pointers/thresholds/availability, interrupt-debug status, debug index, preemption status, and privilege violation addresses.
- PA/GE/UTCL1 state: frontend FIFO depths, memory-controller timestamp resolution, UTCL1 fault/retry/PRT reporting, WD/IA UTCL1 control/status bits, geometry engine status, static CU disable/control fields, pipe control, and VGT reset debug.
- Compute dispatch state: dispatch enable/mode flags, dimensions and start coordinates, per-axis full/partial thread counts, program and packet addresses, scratch base, resource descriptors, VMID, resource throttling/placement limits, static CU masks, temporary ring sizing, restart coordinates, trace enable, and dispatch/threadgroup identifiers.

Because this is a mask header, there is no synchronization, locking, allocation, or lifetime ownership here. Correctness depends on consumers applying matching shift/mask pairs to the right GC 12.0.0 register offsets.

## Dependencies

This chunk depends on the surrounding generated header contract:

- The include guard and license are outside this range at the top of the file.
- Register address macros are expected to come from sibling GC 12.0.0 offset headers, not from this file.
- Consumers depend on stable macro names matching AMD register specifications and other generated ASIC register headers.
- Queue definitions are patterned after neighboring SDMA queue chunks. Queue 5 is split before this chunk, queue 6 and queue 7 are complete here, and additional SDMA/compute definitions continue outside this range.

Observed repository integration includes AMDGPU/KFD/MES/SDMA v12 implementation files including `gc/gc_12_0_0_sh_mask.h`. This chunk therefore forms part of a compile-time hardware abstraction layer for GC 12.0.0 register programming and diagnostics.

## Risks

- Boundary split risk: line 5109 starts after `SDMA1_QUEUE5_MIDCMD_CNTL` and `SDMA1_QUEUE5_MIDCMD_DATA0`; consumers or merged research must combine this with the previous chunk to understand the full queue 5 mid-command state layout.
- Boundary split risk: line 7584 stops in the middle of `COMPUTE_REQ_CTRL`; the remaining shift definitions and all masks for that register are in the next chunk.
- Generated-header drift risk: changing a numeric mask or shift manually can silently corrupt MMIO register programming. There are no local tests in the header to catch a wrong bit position.
- Type-width risk: masks use `L` or `UL` suffixes. They are intended as 32-bit register masks, so consumers should avoid assumptions that depend on host `long` width beyond ordinary C integer conversion rules.
- Copy-pattern risk: `SDMA1_QUEUE6_*` and `SDMA1_QUEUE7_*` are nearly identical. A single wrong queue number, field name, mask, or shift would be hard to spot in review but could target the wrong SDMA queue.
- Hardware-generation risk: these masks are GC 12.0.0 specific. Reusing them with GC 12.1.0 or older GC families can compile but produce incorrect register accesses if field layouts differ.
- Reserved/diagnostic field risk: some fields expose low-level reset, trap, privilege violation, clock-gating, and debug controls. Incorrect writes by consumers may hang or reset hardware blocks.

## Unresolved Cross-Chunk References

- Previous chunk: full context for `SDMA1_QUEUE5_CONTEXT_SWITCH_STATUS`, `SDMA1_QUEUE5_MIDCMD_CNTL`, and `SDMA1_QUEUE5_MIDCMD_DATA0` appears immediately before line 5109.
- Previous chunk: the address block that owns the `SDMA1_QUEUE5/6/7` queue definitions begins before this range.
- Next chunk: `COMPUTE_REQ_CTRL` is incomplete at line 7584. The remaining shifts for `GLOBAL_SCANNING_EN`, `ALLOCATION_RATE_THROTTLING_THRESHOLD`, and `DEDICATED_PREALLOCATION_BUFFER_LIMIT`, plus all `COMPUTE_REQ_CTRL__*_MASK` definitions, begin after this range.
- Next chunk: additional `gc_gfx_cpwd_cpwd_shdec` compute-state registers follow after `COMPUTE_REQ_CTRL`, beginning with `COMPUTE_STATIC_THREAD_MGMT_SE8` and user accumulator fields.
- Whole-file merge: consumers need the paired register-offset header and other chunks of this mask header to map these field masks to complete register address definitions and the rest of the GC 12.0.0 hardware namespace.
