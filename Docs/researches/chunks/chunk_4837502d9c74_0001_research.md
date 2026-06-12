# Chunk Research: chunk_4837502d9c74_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 1-2453

## Scope and Purpose

This chunk is the opening segment of the generated AMD GPU GC 12.1.0 register offset header. It contains the MIT-style AMD copyright/license preamble, the include guard `_gc_12_1_0_OFFSET_HEADER`, and the first 2,401 preprocessor definitions in the file. The definitions are symbolic register offsets and base-index selectors for SDMA-related GC address blocks.

The visible source is declarative, not executable C logic. Its exported API is a large macro namespace consumed by AMDGPU code and adjacent generated register-field headers to form MMIO register addresses, table entries, register programming sequences, diagnostics, and debug/performance counter access.

## Exported API Surface

The chunk exports preprocessor macros with two dominant forms:

- `reg...` register offset macros, for example `regSDMA0_SDMA_DEC_START`, `regSDMA0_SDMA_QUEUE0_RB_CNTL`, `regSDMA0_SDMA_VM_CTX_LO`, and `regSDMA1_SDMA_QUEUE9_MIDCMD_DATA3`.
- `reg..._BASE_IDX` companion macros, which select the register base index used by AMDGPU register-access helpers.

The visible range defines 1,200 register-offset macros and 1,200 `_BASE_IDX` macros, plus the include guard macro. Every visible register macro has a base-index companion through the line-2453 cut point.

Address blocks visible in this chunk:

- Lines 28-1193: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec`, base address comment `0x4980`. This is the main `SDMA0` decode block with public SDMA control/status registers and queues 0-9.
- Lines 1196-1235: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmahypdec`, base address comment `0x3e200`. This exposes `SDMA0` virtualization/hypervisor context, public/context register type controls, VM control, and instruction-cache base/control registers. These use `_BASE_IDX` value `1`.
- Lines 1238-1241: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmapspdec`, base address comment `0x3f200`. This exposes `regSDMA0_SDMA_MCU_DM_FROM_RST_ADDR_OFFSET` with `_BASE_IDX` value `1`.
- Lines 1244-1279: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmaperfsdec`, base address comment `0x37880`. This exposes SDMA0 performance counter configuration and selector registers with `_BASE_IDX` value `1`.
- Lines 1282-1311: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmaperfddec`, base address comment `0x35980`. This exposes SDMA0 performance counter low/high result registers with `_BASE_IDX` value `1`.
- Lines 1314-1317: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmapwrdec`, base address comment `0x3c430`. This exposes `regSDMA0_GFX_ICG_SDMA_CTRL` with `_BASE_IDX` value `1`.
- Lines 1320-2453: start of `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec:1`, base address comment `0x6180`. This is the main `SDMA1` decode block, visible from general SDMA1 control/status registers through part of queue 9.

## Register Families in This Chunk

The `SDMA0` main block starts with global SDMA registers: decode start, MCU misc control, microcode revision, global timestamp low/high, power/control/cache/chicken bits, ring-buffer read-pointer fetch, IB offset fetch, program/status registers, HBM page configuration, freeze controls, process/global quantum, watchdog, queue status, ID/version, atomic controls, DCC, UTCL1 controls/status/invalidation/XNACK registers, error logging, dummy registers, MCU counter, CRD/RLC clock-gating controls, GPU IOV violation logs, TLBI/GCR control, invalid address capture, clock-gating status, scratch RAM, timestamp, queue reset/dequeue requests, CE control, RAS/poison/memhub controls.

The visible queue blocks are highly regular. For `SDMA0`, queues 0-9 are complete in this chunk. For `SDMA1`, queues 0-8 are complete, and queue 9 is partial. Each full queue block includes ring-buffer control/base/read/write pointer registers, read-pointer address registers, IB control/read-pointer/offset/base/size registers, doorbell/log/offset registers, context save area low/high registers, schedule/preempt/dummy controls, write-pointer polling address registers, AQL/minor pointer/context-switch controls, mid-command control/data slots, utilization low/high, wait threshold, MQD base/control, context status, and dummy registers.

The queue register offset pattern is regular but sparse: each queue has a stride-like layout with reserved gaps, including skips before `CONTEXT_SWITCH_STATUS` and between queue blocks. For `SDMA0`, queue 0 begins at offset `0x0200`, queue 9 ends at `0x044f`, and the following hypervisor block jumps to `0x5880`. For `SDMA1`, the equivalent public block starts at `0x0600`, queue 0 begins at `0x0800`, queue 8 ends at `0x0a13`, and the chunk ends in queue 9 at `regSDMA1_SDMA_QUEUE9_MIDCMD_DATA3` offset `0x0a3f`.

## Control Flow and State Model

There is no runtime control flow in this chunk. The only compile-time control is the include guard:

- `#ifndef _gc_12_1_0_OFFSET_HEADER`
- `#define _gc_12_1_0_OFFSET_HEADER`

The closing `#endif` is outside this chunk, so consumers see this section only as part of the complete header. State is represented symbolically by constants that name hardware register locations. The stateful hardware concepts implied by the names include SDMA engine state, queue ring-buffer pointers, indirect-buffer state, doorbell state, VM/context state, performance counter state, error/poison/RAS state, clock/power gating state, scratch RAM access, and virtualization controls.

The `_BASE_IDX` values are part of the state-addressing contract. Public SDMA0 and SDMA1 main decode registers in this chunk use base index `0`; the SDMA0 hypervisor/PSP/performance/power blocks use base index `1`. Callers that combine a register offset with the wrong base index would address a different MMIO aperture.

## Dependencies and Integration Points

This header has no `#include` dependencies in the visible range. Its consumers are expected to include it alongside related generated headers, commonly mask/shift headers such as `gc_12_1_0_sh_mask.h` or AMDGPU register-access helper definitions. The macros are raw constants and depend on external code for:

- Choosing an MMIO aperture from `_BASE_IDX`.
- Combining base addresses and offsets into physical or logical register access operations.
- Applying field masks/shifts for individual register bitfields.
- Selecting the proper SDMA instance and queue number in higher-level driver logic.

The file path places it under `drivers/gpu/drm/amd/include/asic_reg/gc`, which indicates this is an ASIC-specific generated register description for AMD GC hardware, not portable driver logic.

## Risks and Edge Cases

The main risk is silent hardware misprogramming if any offset or `_BASE_IDX` value is stale, mistyped, or paired with the wrong register name. These macros are compile-time constants; ordinary compiler checks will not validate them against hardware.

The generated pattern is dense and repetitive, which makes manual review error-prone. Queue blocks have reserved gaps and non-contiguous addresses, so consumers must not infer every address linearly without respecting the explicit constants.

The same functional pattern appears for `SDMA0` and `SDMA1`, but with different offsets and address block comments. Copy/paste or generator errors could shift one instance without obvious syntax failures. The `SDMA1` block begins in this chunk but does not finish here, so cross-chunk validation is needed before treating the SDMA1 register set as complete.

The address block comments carry base addresses, while the macros carry offset-like values and `_BASE_IDX` values. Consumers should treat the macros as the authoritative compile-time interface and not parse comments for behavior.

## Unresolved Cross-Chunk References

The header guard is opened in this chunk but closed after line 2453. The final `#endif` and any later address blocks are outside this report.

The `SDMA1` main decode block is incomplete at the chunk boundary. This chunk ends at `regSDMA1_SDMA_QUEUE9_MIDCMD_DATA3_BASE_IDX`; the remaining queue 9 definitions, any subsequent SDMA1 hypervisor/PSP/perf/power blocks, and later GC address blocks must be covered by following chunks.

Whole-file consumers and the merged per-file report should verify whether later chunks continue the same `SDMA1` queue pattern through `MIDCMD_DATA10`, utilization, MQD, context status, and dummy registers, and whether later blocks introduce additional non-SDMA GC register namespaces.
