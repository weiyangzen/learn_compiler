# Chunk Research: chunk_7f289ced8b5c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`  
Line range: 1-4811

## Scope and Role

This chunk is the opening slice of the generated AMD GFX 7.2 register shift/mask header. It contains no executable C code; its API is a set of preprocessor constants that describe bit masks and bit shifts for fields inside graphics core registers. Consumers pair these constants with the matching GFX 7.2 offset header and AMDGPU register read/write helpers to build register values, extract status bits, and perform read-modify-write sequences.

The visible range covers the file license, include guard, and register field definitions for several major GCA blocks: color buffer (`CB_*`), command processor (`CP_*`, `CPC_*`, `CPF_*`, `CPG_*`), depth buffer (`DB_*`), backend/tile configuration (`CC_*`, `GC_USER_*`, `GB_*`), RAS/EDC signature controls, and the beginning of graphics register bus manager status (`GRBM_*`). The chunk ends in the middle of the `GRBM_STATUS2` field family at line 4811.

## Visible APIs

- Lines 1-25 provide the generated-header comment, AMD copyright/license, and include guard `GFX_7_2_SH_MASK_H`.
- Lines 27-980 define color-buffer field masks/shifts. This includes blend constants, `CB_COLOR_CONTROL`, per-render-target `CB_BLEND{0..7}_CONTROL`, `CB_COLOR{0..7}` base/pitch/slice/view/info/attrib/compression/clear fields, target and shader masks, CB hardware-control registers, CB performance counters, clock-gating controls, and CB debug buses.
- Lines 981-1454 begin command-processor definitions for deferred-write/data paths, graphics ring buffers, interrupts/status for ring 0/1/2, device IDs, priority counters, endian swap, VMID selection, CP microcode address/data registers, clock controls, power and memory sleep controls, ECC first-occurrence fields, and PQ write-pointer polling.
- Lines 1489-2296 define CP compute pipe front-end groups: `CPC_*`, `CP_ME{1,2}_PIPE{0..3}_INT_*`, ME pipe priorities, program counter and interrupt routine start addresses, context controls, VMID reset/preempt, CPC/CPF status/busy/stalled fields, MEC controls, scratch access, CPG/CPC/CPF performance counters, draw object/window fields, PRT LOD stats, and several CE/DE counters.
- Lines 2347-2780 define event/fence/statistics, stream-out and pipeline stats addresses, 64-bit low/high primitive and invocation counters, scratch registers, atomic pre-operation fields, append and semaphore addresses, cache coherency controls and status, CP DMA source/destination/control/command fields, and PFP indirect-buffer/load controls.
- Lines 2781-3242 define CP scratch and queue/internal-buffer state: RB/IB/CE offsets and preambles, stalled/busy/stat debug fields, header dumps, MC tag controls, ME control halt/step/invalidate bits, RB read/write pointers, CE/IB/ST base and size registers, ROQ/STQ/MEQ thresholds and availability, queue status registers, interrupt debug, and perfmon controls.
- Lines 3243-3452 define ring/pipe/VMID selectors and the high-priority/compute dispatch queue register API: HPD EOP base/control, MQD base/control, HQD active/VMID/persistent-state/priority/quantum, PQ base/read/write pointer/report/doorbell/control, IB base/read pointer/control, IQ timer/read pointer, dequeue, DMA offload, semaphore/message/atomic fields, and HQ scheduler status.
- Lines 3453-4162 define depth-buffer register fields for Z/stencil read/write bases, depth/stencil surface metadata, render/count/override/EQAA/shader/depth/stencil controls, clear values, HTILE surface, preload, stencil masks, shader-result comparison state, alpha-to-mask, DB performance counters, debug registers, credit/watermark/subtile/FIFO/cacheline/clock controls, Z-pass counts, DB read debug, and occlusion counters.
- Lines 4163-4668 define render-backend redundancy/disable fields, `GB_ADDR_CONFIG`, backend map, GPU ID, RB daisy chain, `GB_TILE_MODE{0..31}` tile-layout fields, and `GB_MACROTILE_MODE{0..15}` macro-tile fields.
- Lines 4669-4732 define graphics-block EDC and RAS signature registers, including EDC force/ded/bypass controls and full-width signatures for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI blocks.
- Lines 4733-4811 define GRBM CAM/remap, timeout/skew/power controls, full `GRBM_STATUS`, and the first part of `GRBM_STATUS2` through `GRBM_STATUS2__ME2PIPE0_RQ_PENDING_MASK`.

## Register Field Structure

The dominant API pattern is `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. The field masks are 32-bit constants without the `L` suffix used by newer generated headers, and full-register data fields use `0xffffffff`. Some generated names intentionally contain doubled suffix words, such as `CB_HW_CONTROL__DISABLE_FULL_WRITE_MASK_MASK` and `RAS_SIGNATURE_MASK__INPUT_BUS_MASK_MASK`, because the hardware field itself is named `*_MASK`.

Several register families are intentionally repeated by instance. `CB_BLEND{0..7}_CONTROL`, `CB_COLOR{0..7}_*`, `CP_RB{0,1,2}_*`, `CP_INT_*_RING{0,1,2}`, `CP_ME{1,2}_PIPE{0..3}_*`, `GB_TILE_MODE{0..31}`, and `GB_MACROTILE_MODE{0..15}` share field layouts or near-layouts across instances. Consumers can use these constants in table-driven code, but the exact register prefix remains part of the API and should not be collapsed casually.

The chunk exposes several sensitive bitfield domains:

- Address fields encoded in alignment units, such as `BASE_256B`, address high halves, and queue pointers shifted by two bits.
- Enable/status/control fields for command rings, interrupts, compute queues, coherency, DMA, semaphores, event writeback, and CP micro-engine halting.
- Graphics memory layout fields in `GB_ADDR_CONFIG`, `GB_TILE_MODE*`, and `GB_MACROTILE_MODE*`, which control pipe count, interleave, bank layout, array/tile modes, tile split, sample split, and macro tile shape.
- Busy/clean/status fields such as `GRBM_STATUS__GUI_ACTIVE_MASK`, `GRBM_STATUS__CP_BUSY_MASK`, `GRBM_STATUS__DB_BUSY_MASK`, and `GRBM_STATUS__CB_BUSY_MASK`, used by hang, idle, reset, and diagnostic paths.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard:

1. If `GFX_7_2_SH_MASK_H` is not defined, the preprocessor exposes the macro body.
2. Driver code includes this file alongside register address definitions for the GFX 7.2 ASIC generation.
3. Runtime logic in consumers uses these constants with MMIO helpers such as `RREG32`/`WREG32` and bit operations to program or inspect hardware registers.

The visible macros still influence runtime control flow indirectly. For example, `gfx_v7_0.c` uses `CP_ME_CNTL__ME_HALT_MASK`, `CP_ME_CNTL__PFP_HALT_MASK`, and `CP_ME_CNTL__CE_HALT_MASK` to halt or unhalt command processor engines, `CP_HQD_PQ_*` masks/shifts to set up compute queues, `GB_ADDR_CONFIG__ROW_SIZE_*` to derive memory layout, and `GRBM_STATUS*` busy bits to decide whether the graphics block is idle or hung.

## State and Invariants

- The header encodes hardware register layout, not software-owned state. The constants are compile-time ABI between the GFX 7.2 register map and CIK-era AMDGPU/KFD/PM code.
- The line range is internally valid as C preprocessor content but not semantically complete for all started register families. It ends after the mask for `GRBM_STATUS2__ME2PIPE0_RQ_PENDING` and before that field's shift macro.
- Repeated fields preserve fixed bit positions across many instances. For example, `CB_BLENDn_CONTROL` repeats source/dest blend, combine function, enable, and ROP disable fields for render targets 0-7.
- Queue and memory-address fields rely on alignment invariants. Several masks omit low bits or encode values in 256-byte units, so consumers must pass pre-shifted or appropriately aligned addresses as expected by the specific register.
- Interrupt/status groups frequently have parallel enable/status/debug forms. A field-name match does not guarantee identical write semantics; the header only states bit layout.
- Full-width counters and signatures are split into low/high registers where the hardware count is 64-bit. Ordering and snapshot semantics are controlled by consumer code, not by this header.

## Dependencies

- Direct include users in this repository include `amdgpu/gfx_v7_0.c`, `amdgpu/cik.c`, `amdgpu/cik_sdma.c`, `amdgpu/amdgpu_amdkfd_gfx_v7.c`, `amdkfd/kfd_device_queue_manager_cik.c`, `pm/legacy-dpm/kv_dpm.c`, `pm/powerplay/hwmgr/ci_baco.c`, and `pm/powerplay/smumgr/ci_smumgr.c`.
- This header depends conceptually on the matching GFX 7.2 register offset header under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/`; masks alone do not name MMIO addresses.
- Runtime consumers depend on AMDGPU register helpers and ASIC-family code paths for register access, read-modify-write sequencing, polling, barriers, queue setup, power management, and reset handling.
- KFD/HQD/MQD queue fields are coupled to compute queue descriptor structs and queue-manager code. The header defines the layout, while queue lifecycle and doorbell semantics live in KFD/AMDGPU code.
- CB/DB/GB tile and surface fields are coupled to GPU memory-layout decisions in CIK graphics setup and to user-mode expectations for render target/depth target programming.

## Risks and Invariants to Preserve

- Any incorrect mask or shift can silently program the wrong hardware bits. The highest-risk fields in this chunk are CP halt/step/invalidate, ring buffer control, interrupt enable/status, HQD/MQD queue setup, semaphore/atomic addresses, CP DMA controls, cache coherency actions, GB address/tile modes, and GRBM busy/status bits.
- The repeated register families invite copy/paste drift. A macro from the wrong instance may compile but target the wrong field name or hide an ASIC-generation mismatch during review.
- Do not normalize generated doubled names like `*_MASK_MASK`; downstream code can depend on exact macro spelling.
- Signedness matters for high-bit masks such as `0x80000000`. Consumer expressions should keep these in unsigned 32-bit register contexts to avoid sign-extension surprises or compiler warnings.
- This chunk includes status and interrupt bits but not the associated clear/poll ordering rules. Treating the masks as proof of write semantics would be unsafe without checking consumer code and hardware programming guides.
- The chunk boundary can mislead automated summarizers: `GRBM_STATUS2` is incomplete here, so a merged report must incorporate the next chunk before documenting all `GRBM_STATUS2` fields.

## Unresolved Cross-Chunk References

- Line 4812 defines `GRBM_STATUS2__ME2PIPE0_RQ_PENDING__SHIFT`; later `GRBM_STATUS2` fields for ME2 pipes, RLC, TC, CPF, CPC, and CPG are outside this chunk.
- Subsequent chunks continue GRBM per-shader-engine status (`GRBM_STATUS_SE*`) and likely many more GCA blocks such as graphics config, RLC, shader, SPI, VGT, PA, and other pipeline registers.
- This chunk does not show the matching register address definitions from the GFX 7.2 offset header, so address-to-mask pairing must be resolved outside the chunk.
- This chunk does not show the call sites that impose locking, reset sequencing, queue ownership, polling timeouts, or read/write side effects for the exposed fields.
