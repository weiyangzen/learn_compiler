# Chunk Research: chunk_7d1d7f0dbde6_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`  
Line range: 1-4616

## Scope and Purpose

This chunk is the first 4616 lines of the AMD GFX 8.1 generated register field mask header. It starts with AMD's MIT-style license block, opens the `GFX_8_1_SH_MASK_H` include guard, and defines preprocessor constants for register bit masks and bit shifts. There are no C functions, structs, enums, global objects, or executable statements in this range.

The visible register coverage is split between the color buffer block (`CB_*`) and the command processor / compute queue block (`CP_*`, `CPC_*`, `CPF_*`, `CPG_*`). The range ends exactly after `CP_HQD_HQ_STATUS1__STATUS__SHIFT`; the next register, `CP_HQD_HQ_CONTROL1`, starts after this chunk.

## APIs

The public API is a compile-time macro namespace. Each hardware register field is represented by two constants:

- `<REGISTER>__<FIELD>_MASK`, containing the field's already-positioned bit mask.
- `<REGISTER>__<FIELD>__SHIFT`, containing the right-shift amount for extracting or placing the field.

There are 4591 `#define` directives in this range: the include guard plus 2295 mask/shift pairs. Callers typically use these macros with register values read from MMIO or with register dwords being built for MMIO writes, for example by clearing a field with the mask and shifting a new field value by the shift constant.

Major macro families in this chunk:

- Color blend and render-target state: `CB_BLEND_RED/GREEN/BLUE/ALPHA`, `CB_COLOR_CONTROL`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`.
- Color target descriptors for slots 0-7: `CB_COLORn_BASE`, `PITCH`, `SLICE`, `VIEW`, `INFO`, `ATTRIB`, `DCC_CONTROL`, `CMASK`, `CMASK_SLICE`, `FMASK`, `FMASK_SLICE`, `CLEAR_WORD0/1`, and `DCC_BASE`.
- Color buffer masks and debug/perf state: `CB_TARGET_MASK`, `CB_SHADER_MASK`, `CB_HW_CONTROL`, `CB_DCC_CONFIG`, `CB_PERFCOUNTER*`, `CB_CGTT_SCLK_CTRL`, and `CB_DEBUG_BUS_1` through `CB_DEBUG_BUS_22`.
- CP deferred/data-fill and ring setup: `CP_DFY_*`, `CP_RB*_*`, `CP_RB_CNTL`, ring read/write pointer address fields, doorbell range/control fields, and write-pointer polling control.
- CP/CPC/CPF interrupt enable/status/debug registers: `CP_INT_CNTL*`, `CP_INT_STATUS*`, `CPC_INT_CNTL`, `CPC_INT_STATUS`, and per-ME/per-pipe interrupt registers.
- Microcode and engine control registers: `CP_PFP_UCODE_*`, `CP_CE_UCODE_*`, `CP_MEC_ME*_UCODE_*`, `CP_ME_CNTL`, `CP_MEC_CNTL`, clock-gating controls, memory sleep controls, and power controls.
- Queue, context, and VMID state: `CP_CONTEXT_CNTL`, `CP_MAX_CONTEXT`, `CP_VMID_*`, `CP_PQ_STATUS`, `CP_HPD_*`, `CP_MQD_*`, and `CP_HQD_*` queue descriptor fields visible up to `CP_HQD_HQ_STATUS1`.
- CP cache/coherency, EOP, streamout, append/atomic, DMA, scratch, and statistics registers: `CP_COHER_*`, `COHER_DEST_BASE_*`, `CP_EOP_*`, primitive/invocation counters, `SCRATCH_*`, `CP_APPEND_*`, `CP_*ATOMIC*`, `CP_DMA_*`, `CP_STALLED_STAT*`, `CP_BUSY_STAT`, and `CP_STAT`.

## Control Flow

This header has no runtime control flow. The only control construct in the chunk is the include guard:

- `#ifndef GFX_8_1_SH_MASK_H`
- `#define GFX_8_1_SH_MASK_H`

The matching `#endif` is outside this chunk because the file continues to line 21368. All other lines in this range are unconditional macro definitions. Any runtime behavior comes from external driver code that includes or otherwise consumes these generated constants while programming GFX 8.1 registers.

## State and Data Model

The chunk does not allocate or mutate software state. It models hardware state as bit layouts for 32-bit register dwords:

- Full-width fields use mask `0xffffffff` and shift `0x0`, meaning the register value is treated as a single raw field.
- Address fields are often split between low and high registers, with low bits masked off when hardware requires alignment, such as `..._ADDR_LO` masks starting at bit 2 or bit 5.
- Repeated color target slots 0-7 share mostly identical layouts for base, pitch, slice, view, info, DCC, CMASK, FMASK, clear color, and metadata base registers.
- Repeated CP ring and pipe definitions represent multiple graphics rings, MEC engines, pipes, interrupt blocks, and queue descriptors. Many fields are replicated across `RING0/1/2`, `ME1/ME2`, and `PIPE0` through `PIPE3`.
- Queue state fields encode VMID, queue size, read/write pointer behavior, doorbell offsets, ATC/cache policy/MTYPE memory attributes, privilege/KMD queue flags, IB state, persistent state, quantum scheduling, and HQ status.
- Coherency and synchronization fields encode cache action enables, destination-base enables, coherent range base/size, wait/signal semaphore addresses, timeout controls, and EOP writeback/data behavior.
- Debug and status fields expose busy/stalled sub-block state across CB, CP, CPC, CPF, CPG, HPD, HQD, and scheduler paths.

Because the macros are independent constants, the compiler does not know which masks belong to which register address, when a field is read-only or write-only, or which combinations are legal for a specific ASIC stepping.

## Dependencies

Direct dependencies are minimal:

- The C preprocessor is the only required language feature.
- This header includes no other files and references no external types, functions, variables, or macros.

Practical use depends on adjacent generated register metadata:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_d.h` supplies the corresponding GFX 8.1 register addresses.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h` supplies related enumerated field values where available.
- Neighboring generation headers such as `gfx_8_0_sh_mask.h` and later `gc/*_sh_mask.h` provide similar but not necessarily identical layouts for other ASIC families.

Repository-wide consumers usually combine address macros, mask/shift macros, and register access helpers in AMDGPU or AMDKFD code. This exact header is not directly included by a visible source file in the current tree search, but the macro names and layouts are part of the generated AMD ASIC register interface used by generation-specific driver code and queue-management code.

## Risks and Edge Cases

The main risk is hardware ABI drift. These constants encode register layouts directly; an incorrect mask or shift can silently program the wrong hardware bits, leading to failed initialization, corrupted render target state, broken queue scheduling, hangs, missed interrupts, or invalid cache/coherency behavior.

The macro namespace is flat and textual. There is no type checking that prevents a caller from combining a field mask from one register with an address for another register, or from using a GFX 8.1 field layout on another generation whose register changed shape.

Several fields control memory routing or privilege-sensitive state, including VMID, ATC, cache policy, MTYPE, KMD queue, privilege state, doorbell offsets, coherent ranges, semaphore addresses, and EOP writeback addresses. Misprogramming these can affect isolation, memory visibility, or command processor liveness.

The repeated per-slot/per-pipe macros invite copy/paste errors. `CB_COLORn_*`, `CP_RB*_*`, `CP_ME*_PIPE*_*`, and `CP_HQD_*` names differ only by small numeric or engine identifiers, but their fields can be consumed in very different setup flows.

Some fields are visibly marked obsolete or reserved, such as `OBSOLETE`, `RSV_*`, and `RSVR_*` fields. Their presence documents the bit positions, but it does not imply those fields are safe for new writes.

The constants are untyped integer literals. Values such as `0x80000000` may participate in C integer promotion rules before being assigned to an unsigned register dword, so callers should use the surrounding driver patterns for `u32` register values and avoid signed arithmetic surprises.

## Unresolved Cross-Chunk References

- The include guard closes after this range, so this chunk is not a complete standalone header.
- The `CP_HQD_*` queue descriptor section continues immediately after the chunk with `CP_HQD_HQ_CONTROL1`, EOP base/control registers, IB/EOP scheduler state, dequeue/active status, context-save/restore, and other queue management fields.
- Later chunks define the rest of the GFX 8.1 register field namespace, including additional CP/HQD/MQD fields and other graphics blocks not visible in lines 1-4616.
- Address definitions are not in this file; mapping these masks to actual MMIO offsets requires `gfx_8_1_d.h` or generated include paths that pair address and mask headers.
- Field value meanings are only partially inferable from names. Legal enum values, reset values, access permissions, and sequencing requirements are outside this chunk and must be resolved from enum headers, ASIC docs, or the driver code that programs these registers.
