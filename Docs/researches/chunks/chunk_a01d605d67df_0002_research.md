# Chunk Research: chunk_a01d605d67df_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Line range: 2517-4990

## Scope

This chunk is a middle slice of the generated GC 9.2.1 register-offset header. It is entirely C preprocessor data: `#define` constants for GPU graphics/compute register offsets and their paired `*_BASE_IDX` segment selectors. It contains no functions, structs, enums, inline helpers, or executable statements.

The requested range starts inside the `gc_cppdec` address block, immediately after `mmCP_DFY_STAT_BASE_IDX`, and ends inside the `gc_gfxudec` address block at `mmCP_CE_IB2_OFFSET_BASE_IDX`. Visible address-block comments show these block boundaries: continued `gc_cppdec`, then `gc_cppdec2`, `gc_spipdec`, `gc_cpphqddec`, `gc_didtdec`, `gc_gccacdec`, `gc_tcpdec`, `gc_gdspdec`, `gc_rasdec`, `gc_gfxdec0`, and the beginning of `gc_gfxudec`.

## APIs And Data Defined

- The public surface is 1,217 register-offset macros named like `mm<REGISTER>` and 1,217 matching `mm<REGISTER>_BASE_IDX` macros.
- `mm<REGISTER>` values are register offsets, such as `mmCP_DFY_ADDR_HI 0x1022`, `mmCP_HQD_PQ_CONTROL 0x1256`, `mmDB_RENDER_CONTROL 0x0000`, and `mmCP_CE_IB2_OFFSET 0x2099`.
- `*_BASE_IDX` values select the SoC15 base segment used by register-access macros. In this chunk, earlier CP/SPI/GDS/RAS blocks use base index `0`; `gc_gfxdec0` and `gc_gfxudec` definitions use base index `1`.
- Several names intentionally alias the same offset. Examples include `mmCP_RB0_BASE`/`mmCP_RB_BASE`, `mmCP_ME0_PIPE_PRIORITY_CNTS`/`mmCP_RING_PRIORITY_CNTS`, `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD`, `mmCP_PIPEID`/`mmCP_RINGID`, and the `mmCP_*ATOMIC*` aliases with `mmCP_ME_*ATOMIC*`.

Major visible register families include:

- CP command processor/debug/ring registers: DFY access, EOP wait, CPC/CPG/CPF UTCL1 controls and errors, ring-buffer base/control/read/write pointers, doorbell ranges, interrupts, VMID/preempt/status, micro-engine priority/int status, firmware program-counter starts, and instruction-cache control.
- CP scheduler and HQD registers: scheduled doorbell controls, GFX MQD base/control/status, HQD active/VMID/persistent state, queue and pipe priority, dequeue request/status, EOP, context-save, PQ/RPQ/IB control, semaphore state, HQ scheduler/status/control, and HQD performance counters.
- SPI and shader/debug controls: arbitration priorities, compute debug and trap controls, wavefront debug registers, compute queue reset, compute-unit resource reservation registers, and shader processor input/format state later in `gc_gfxdec0`.
- DIDT/CAC/TCP/GDS/RAS blocks: dynamic power/throttling indexes/data, CAC and EDC controls, TCP watch/GATCL1/perf counter registers, GDS VMID/OA/GWS/context-switch counters, and RAS signature registers for several graphics sub-blocks.
- `gc_gfxdec0` graphics pipeline context registers: DB depth/stencil/render state, CB color target state for slots 0-7, PA clip/scissor/viewport/su/sc registers, VGT primitive/tessellation/streamout state, SPI shader input/output registers, SX export/downconvert controls, IA/WD controls, and scratch/context registers.
- `gc_gfxudec` user/context command-processor registers: EOP done/fence addresses and data, stream-out and primitive statistics counters, scratch registers, append/fence/preop atomic registers, CP ME/PFP DMA and coherency registers, wait/signal semaphore addresses, and IB/RB offset/preamble tracking.

## Control Flow

There is no direct runtime control flow in this chunk. The macros are compile-time data consumed by AMDGPU code and register-table macros.

The typical consuming flow is:

1. A GC 9.2.1 consumer includes this offset header together with `gc_9_2_1_sh_mask.h`.
2. Code names a register through a token-pasting or direct macro such as `mmCP_*`, `mmSPI_*`, `mmGDS_*`, `mmDB_*`, `mmCB_*`, or `mmPA_*`.
3. SoC15 register access helpers combine the offset with the selected base segment from `*_BASE_IDX`.
4. MMIO read/write/update helpers access the resulting hardware address.

Because the chunk defines only address data, it affects behavior indirectly. A wrong offset or base index can redirect later command processor, compute queue, shader, GDS, RAS, DB/CB/PA/VGT/SPI, coherency, scratch, or DMA programming to the wrong register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to address GPU hardware state. The visible register names cover command queues and ring buffers, doorbells, VMID/preemption state, micro-engine scheduling, compute queue descriptors, shader/graphics pipeline context, depth/color state, GDS allocation and counters, RAS signatures, streamout and primitive counters, scratch state, coherency controls, semaphore waits/signals, and CP DMA command state.
- Offset/base-index pairs are part of the address contract. The same numeric offset can be valid only under its intended base segment, and some aliases deliberately share an offset under the same segment.
- The header preserves generated ordering and naming conventions used by token-pasting consumers; the names are as important as the numbers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c` includes this header and the matching `gc_9_2_1_sh_mask.h` for GC register access in the graphics hub code.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` includes this header as part of the Vega12 hardware-manager register set.
- The matching field definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`; this offset chunk does not define bit shifts or masks.
- Register access depends on AMDGPU/SOC15 helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_GET_FIELD`, and SoC base-address tables/macros that interpret the `*_BASE_IDX` selectors.
- Neighbor GC 9.x offset headers may have similar register names, but this file is the GC 9.2.1-specific generated register contract.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any edit to an offset or `*_BASE_IDX` can silently change the hardware register accessed by consumers.
- Offset and base-index macros must stay paired. This range is internally balanced, but it starts after the first two `gc_cppdec` register pairs and ends before the rest of `gc_gfxudec`.
- Duplicate offsets are not automatically errors; this chunk contains intentional compatibility aliases and alternate names for the same register location.
- The base index changes from `0` in the CP/SPI/GDS/RAS-style address blocks to `1` at `gc_gfxdec0` and remains `1` in the visible `gc_gfxudec` portion. Moving a register name across that boundary or copying a base index mechanically would be dangerous.
- Gaps in numeric offsets are expected because the generated map omits reserved or out-of-scope registers. Gap checks must not treat non-contiguous values as defects without the hardware register database.
- Token-pasting consumers require exact macro spelling, including the `mm` prefix, instance numbers, and `_BASE_IDX` suffix.
- This is not a standalone header slice. The include guard, earlier register definitions, later register definitions, and closing `#endif` live outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 2517 contain the file license, include guard, earlier GC address blocks, and the first two visible `gc_cppdec` registers (`mmCP_DFY_CNTL` and `mmCP_DFY_STAT`) for the block continued here.
- Lines after 4990 contain the remainder of `gc_gfxudec`, including more CE command-buffer, indirect-buffer, dequeue, interrupt, GDS, DMA, preemption, performance, and command-processor registers.
- Field-level semantics for every register require `gc_9_2_1_sh_mask.h` and the hardware register specification; this chunk only provides offsets and base indexes.
- Absolute MMIO addresses require the SoC15 base-address data used by the access macros. The address-block comments list base addresses, but the code path that combines them with `*_BASE_IDX` is outside this chunk.
- The executable flows that program these registers are outside the header, primarily in AMDGPU graphics, powerplay, command processor, queue, VM, and register access code.
