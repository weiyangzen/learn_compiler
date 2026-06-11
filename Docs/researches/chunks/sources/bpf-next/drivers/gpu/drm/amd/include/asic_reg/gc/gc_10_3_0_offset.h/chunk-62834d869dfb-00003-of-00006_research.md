## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

Partial header chunk defining AMD GC 10.3.0 GPU register offset macros. The visible content is entirely preprocessor constants mapping register names to numeric offsets plus paired `_BASE_IDX` constants. It is data/configuration for low-level AMDGPU register access, not executable logic.

Purpose: provides symbolic MMIO/register offsets for multiple GC address blocks, including compute queue/HQD registers, DIDT/CAC power-management registers, TCP watch/perf registers, GDS registers, graphics context registers, uconfig registers, and MES control/status registers.

Important symbols/configuration:
- HQD/CP queue registers around `0x1fc1`-`0x1fe8`, e.g. `mmCP_HQD_DEQUEUE_REQUEST`, `mmCP_HQD_EOP_*`, `mmCP_HQD_PQ_WPTR_*`, `mmCP_HQD_DEQUEUE_STATUS`.
- Address-block comments document hardware regions and base addresses, e.g. `gc_didtdec` base `0xca00`, `gc_gfxdec0` base `0x28000`, `gc_gfxudec` base `0x30000`, `gc_cprs64dec` base `0x32000`.
- GDS VMID/resource definitions cover VMID 0-15 base/size, GWS, OA, context-switch counters, reset, and memory clean registers.
- `gc_gfxdec0` defines many graphics pipeline context registers with `_BASE_IDX 1`: DB depth/stencil, PA scissor/viewport/clip, SPI shader inputs, SX blend, CB color targets 0-7, VGT/GE draw and tessellation state.
- `gc_gfxudec` defines CP event, counter, DMA, coherency, scratch, indirect-buffer, GDS, streamout, trap screen, thread trace, and remap registers.
- Aliased registers share offsets, such as `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD`, `mmCP_HQD_HQ_SCHEDULER0`/`mmCP_HQD_HQ_STATUS0`, `mmCP_RINGID`/`mmCP_PIPEID`, and several CP atomic/preop aliases.
- Chunk ends mid-definition at `#define`, so this is not a complete file view.

Dependencies/integration role: consumers likely include AMDGPU driver source that uses these macros with register read/write helpers and related mask/shift headers. The `_BASE_IDX` value is part of AMD’s generated register addressing scheme; visible blocks use base index `0` for earlier GC blocks and `1` for graphics/uconfig/MES regions.

Risks:
- These constants are hardware ABI-like definitions; wrong offsets or base indices can cause invalid MMIO access, GPU hangs, corruption, or silent misprogramming.
- Duplicate aliases are intentional-looking and should not be deduplicated mechanically.
- Because this chunk starts and ends inside the file, include guards, includes, generation metadata, and later definitions are unavailable.
- The visible numeric offsets are relative symbolic offsets; address-block base comments should not be confused with the macro values themselves without checking the register access layer.

Study notes: read this as generated hardware register metadata. Group related register families by prefix (`CP_`, `GDS_`, `PA_`, `DB_`, `CB_`, `VGT_`, `SPI_`, `MES_`) and by address-block comment. For compiler or binary-tooling study, the main relevance is how kernel code names hardware state and exposes stable constants for command processor, graphics pipeline, synchronization, counters, and queue management.
