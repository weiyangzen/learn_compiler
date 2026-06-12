# Chunk Research: chunk_e83888d29437_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`  
Line range: 2500-4947

## Scope

This chunk is a generated AMD GPU register-offset header slice for the GC 9.4.3 graphics core. It does not contain executable C logic; its API surface is the set of preprocessor constants consumed by AMDGPU register access helpers such as `SOC15_REG_OFFSET()`, `RREG32_SOC15()`, `WREG32_SOC15()`, and `WREG32_SOC15_RLC()`.

The range begins in the middle of the `xcd0_gc_shdec` shader-programmer register list from the previous chunk, covers several complete address blocks, covers most of the `xcd0_gc_gfxdec0` graphics context block, and ends just after the start of `xcd0_gc_gfxudec`. Every register macro is paired with a `*_BASE_IDX` macro that selects the base-address table entry used by SOC15 address calculation.

## Address Blocks Covered

- Lines 2500-2715: tail of an earlier block, covering `SPI_SHADER_USER_DATA_LS_14` through `LS_31`, `SPI_SHADER_USER_DATA_COMMON_0` through `COMMON_31`, and compute dispatch/program/user-data registers `COMPUTE_*` from `COMPUTE_DISPATCH_INITIATOR` through `COMPUTE_NOWHERE`. These all use base index `0`.
- Lines 2718-3079: `addressBlock: xcd0_gc_cppdec`, base address `0xc080`, with 180 register offsets. This block covers CP debug/DFY registers, CP ring-buffer base/control/read/write pointer registers, doorbell ranges, interrupt status/control, ECC status, context control, VMID/preempt/status, and UTCL1 error/status registers. These all use base index `0`.
- Lines 3082-3141: `addressBlock: xcd0_gc_cppdec2`, base address `0xc600`, with 29 register offsets. This block covers scheduler doorbell controls, DSM controls for CPF/CPG/CPC, GFX MQD control/base/status registers, UTCL1 status registers, CP soft reset, and CPC graphics control. These all use base index `0`.
- Lines 3144-3263: `addressBlock: xcd0_gc_spipdec`, base address `0xc700`, with 59 register offsets. This block covers SPI arbitration, wave-debug/trap controls, scratch address checking, queue reset, CU reservation masks/enables, wavefront context save, and arbitration control. These all use base index `0`.
- Lines 3266-3403: `addressBlock: xcd0_gc_cpphqddec`, base address `0xc800`, with 68 register offsets. This is the hardware queue descriptor block: MQD base, HQD active/VMID/priority/quantum, PQ base/read/write/report/doorbell controls, IB controls, dequeue/offload/semaphore/message/atomic fields, HQ scheduler/status/control aliases, EOP queue state, context-save state, GDS resource state, and AQL dispatch fields. These all use base index `0`.
- Lines 3406-3453: `addressBlock: xcd0_gc_tcpdec`, base address `0xca80`, with 23 register offsets. This block exposes TCP watchpoint address/control registers, L1/UTCL1 control/status, DSM control, and perfcounter filter controls. These all use base index `0`.
- Lines 3456-3693: `addressBlock: xcd0_gc_gdspdec`, base address `0xcc00`, with 118 register offsets. This block covers GDS per-VMID base/size, GWS and OA per-VMID ownership, reset registers, compute wave ID, context-switch status/counters for compute/gfx shader stages, and GS/PS/VS context-switch counters. These all use base index `0`.
- Lines 3696-3753: `addressBlock: xcd0_gc_rasdec`, base address `0xce00`, with 28 register offsets. This block covers RAS signature control/mask and signature registers for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI units. These all use base index `0`.
- Lines 3756-4925: `addressBlock: xcd0_gc_gfxdec0`, base address `0x28000`, with 584 register offsets. This is a large graphics context block for DB, PA, CB, SPI, VGT, IA, CP context, scissor/viewport/clip, blend, depth/stencil, draw/init, tessellation/GS/streamout, antialiasing, NGG/binning, and CB color target registers. These all use base index `1`.
- Lines 4928-4947: start of `addressBlock: xcd0_gc_gfxudec`, base address `0x30000`, with the first 9 visible register offsets. This chunk includes EOP done address/data, last fence, stream-out address, and the low half of primitive-written counter 0. These use base index `1`; the rest of `gfxudec` continues in the next chunk.

## APIs And Macro Families

The "entry points" are macro names, not functions. The visible convention is:

- `regFOO` expands to a register offset within its address block.
- `regFOO_BASE_IDX` expands to the base table index for `FOO`.
- Names with shared numeric values are compatibility aliases. Examples in this chunk include `regCP_RB0_BASE`/`regCP_RB_BASE`, `regCP_RB0_CNTL`/`regCP_RB_CNTL`, `regCP_ME0_PIPE_PRIORITY_CNTS`/`regCP_RING_PRIORITY_CNTS`, `regCP_ME0_PIPE0_PRIORITY`/`regCP_RING0_PRIORITY`, `regCP_ECC_DMA_FIRST_OCCURRENCE`/`regCP_ECC_FIRSTOCCURRENCE`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`, and `regCP_PIPEID`/`regCP_RINGID`.
- Indexed families encode hardware arrays as individual macros rather than C arrays. Important visible arrays include `SPI_SHADER_USER_DATA_*`, `COMPUTE_USER_DATA_0..15`, `CP_RB*_...`, scheduler doorbell controls `SCH_0..7`, CU reservation fields, `GDS_VMID0..15`, `GDS_GWS_VMID0..15`, `GDS_OA_VMID0..15`, viewport/scissor arrays `0..15`, clip rectangles `0..3`, user clip planes `0..5`, PS input controls `0..31`, MRT blend/epitch `0..7`, streamout buffers `0..3`, AA sample-location grids, and CB color targets `0..7`.

Major families visible in this chunk:

- SPI and compute user-data/dispatch registers: shader LS/common user-data registers, compute dispatch dimensions/start/thread counts, compute program address/resource registers, scratch/wave-restore addresses, thread trace, relaunch, checksum, and compute user-data slots.
- CP/CPC/CPF/CPG registers: ring-buffer setup, queue priorities, doorbells, interrupt control/status, program counter starts, context/preempt/VMID controls, UTCL1 and ECC status, MQD controls, and soft reset.
- HQD registers: active bit, VMID, persistent state, pipe/queue priority, PQ/IB/EOP queues, doorbell/poll/report addresses, dequeue, AQL dispatch, context-save, and GDS resource state.
- TCP registers: watchpoints and cache/translation control/status.
- GDS/GWS/OA registers: per-VMID partitioning/ownership and context-switch accounting.
- RAS signature registers: per-block signature/capture points for diagnostics.
- Graphics context registers: DB depth/stencil/HTILE state, PA scissor/viewport/clip/raster state, SPI pixel shader input/interpolation state, CB blend/color/decompression state, VGT draw/tessellation/GS/streamout state, IA/WD enhancement controls, and CP context metadata.
- GFXUDEC opening: EOP completion/fence/streamout/primitive-counter state.

## Control Flow

There is no runtime control flow in this header. The effective flow is compile-time macro expansion:

1. A driver source includes `gc/gc_9_4_3_offset.h`, usually alongside corresponding `*_sh_mask.h` and other GC 9.4.3 headers.
2. Driver code passes a macro such as `regCP_HQD_ACTIVE`, plus its implicit `regCP_HQD_ACTIVE_BASE_IDX`, through SOC15 register helpers.
3. The helper combines the GC hardware IP, instance/XCC selection, base-index table entry, and register offset into an MMIO address.
4. The driver then reads or writes that register through the AMDGPU MMIO/RLC accessor path.

Representative consumers found in this repository:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c` includes this header and uses `regCP_HQD_ACTIVE`, `regCP_HQD_PQ_BASE`, and `regCP_HQD_PQ_BASE_HI` in queue load/unload and active-polling paths with `GET_INST(GC, xcc_id)`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c` includes this header and writes `regCP_HQD_ACTIVE` for KFD queue control.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c` also includes this header for GC 9.4.3 register addressing.
- Cross-generation AMDGPU files such as `gfx_v11_0.c`, `gfx_v12_0.c`, and MES implementations use same-named HQD macros from their own generation-specific offset headers, showing that this header participates in a broader ABI-like naming convention.

## State Model

This chunk defines constants for hardware state, but it does not allocate or mutate C state by itself.

The hardware state represented here includes:

- Shader input/user-data state for LS/common shader slots and compute dispatch state.
- Command processor state for rings, queues, doorbells, interrupts, VMID/preemption, and MQD/HQD queue descriptors.
- TCP debug/watchpoint and cache/translation-control state.
- GDS/GWS/OA partitioning and context-switch counter state.
- RAS diagnostic signature-capture state.
- Graphics render context state for depth/stencil buffers, scissor/viewport/clip planes, rasterization, shader interpolation, blend/color targets, tessellation/GS/streamout, AA, and draw initiation.
- EOP/fence/streamout counter state at the beginning of the user-data/decode block.

Base-index state is important:

- Base index `0` applies through the CP/SPI/TCP/GDS/RAS/HQD/compute blocks in this slice.
- Base index `1` applies to `gfxdec0` and the opening of `gfxudec`.
- Consumers depend on the `regFOO` and `regFOO_BASE_IDX` pair staying synchronized; an offset with the wrong base index points at a different register aperture even if the offset value is unchanged.

## Dependencies

Direct compile-time dependencies:

- The include guard and license/header preamble are defined in chunk 1 of the same file.
- This file is part of the AMDGPU generated ASIC register include set under `drivers/gpu/drm/amd/include/asic_reg/gc/`.
- Consumers generally require matching bitfield headers such as generation-specific `*_sh_mask.h` files to interpret values written to these offsets.

Runtime access dependencies outside this header:

- SOC15 addressing helpers, especially `SOC15_REG_OFFSET()` and access wrappers `RREG32_SOC15()`, `WREG32_SOC15()`, and `WREG32_SOC15_RLC()`.
- AMDGPU GC instance selection such as `GET_INST(GC, xcc_id)`, because GC 9.4.3 devices expose multiple XCC/GC instances and this header names `xcd0` blocks.
- KFD/MES/GFX queue management code that programs HQD and MQD registers.
- Firmware/RLC-mediated write paths where some CP/HQD registers may need indirect/RLC-safe access rather than raw MMIO writes.

Adjacent source context:

- Earlier lines contain the file preamble, include guard, earlier address blocks, and the start of the `xcd0_gc_shdec` shader-programmer register series. This chunk starts at `SPI_SHADER_USER_DATA_LS_14`, so `LS_0..13` and the active address-block comment are outside this range.
- Later lines continue `xcd0_gc_gfxudec` after `regCP_NUM_PRIM_WRITTEN_COUNT0_LO`, including the high half of primitive counter 0, additional primitive-needed/written counters, and later blocks.
- The closing include guard and any final generated-header tail are outside this chunk.

## Risks And Maintenance Notes

- Generated-header risk: hand edits are risky. Macro ordering, offsets, aliases, and base indices are normally generated from ASIC register specifications; manual changes can silently corrupt MMIO addressing.
- Base-index mismatch is a high-impact failure mode. For example, `gfxdec0` offsets are small numbers such as `0x000c` for `regPA_SC_SCREEN_SCISSOR_TL`, but their `BASE_IDX` is `1`; using base index `0` would address the wrong block.
- Cross-generation same-name risk: many macros share names with GC 9.4.2, GC 11, and GC 12 headers but have different offsets. Code must include the correct generation header for the active IP version.
- Alias risk: duplicate register names with the same numeric offset are intentional compatibility aliases. Removing one alias may break older driver paths without changing hardware behavior.
- Boundary risk at line 2500: this chunk starts mid-family and lacks the surrounding address-block comment for the LS/common/compute registers. A merged report must recover the block name/base from the previous chunk.
- Boundary risk at line 4947: `gfxudec` is incomplete here. Any analysis of CP EOP/fence/streamout counters must join with the next chunk.
- Semantic risk: this header only provides offsets. Correct programming also depends on corresponding bit masks, reset/default values, packet sequencing, privilege rules, and firmware/RLC access requirements not visible in this chunk.

## Unresolved Cross-Chunk References

- The exact address block and base-address comment that owns lines 2500-2715 is outside this chunk. Visible offsets and base indices indicate continuation from the previous shader/compute block, but the merged per-file report should name that block from chunk 1.
- `SPI_SHADER_USER_DATA_LS_0..13` precede this chunk; visible lines only cover `LS_14..31`.
- Any complete inventory of compute register defaults, masks, and field semantics requires the associated `gc_9_4_3_sh_mask.h` and default headers, not just this offset file.
- The `gfxudec` block begins at line 4928 but continues past line 4947. The next chunk must cover the high half of primitive counter 0 and the remaining CP/GFX user-decode registers.
- The file-level include guard close and any final generated metadata are beyond this chunk.
