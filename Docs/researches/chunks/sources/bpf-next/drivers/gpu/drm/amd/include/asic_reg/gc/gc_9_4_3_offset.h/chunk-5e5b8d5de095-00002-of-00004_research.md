## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`

This chunk is a partial view of an AMDGPU GC 9.4.3 register-offset header. It consists entirely of C preprocessor `#define` constants mapping symbolic register names to numeric register offsets, plus paired `_BASE_IDX` macros selecting a base-address index. It is ABI/binary-tooling-relevant because these constants are used by low-level driver code to program GPU MMIO/register packets accurately.

Important visible register groups:

- Shader user data and compute dispatch registers:
  - `regSPI_SHADER_USER_DATA_LS_14` through `_31`
  - `regSPI_SHADER_USER_DATA_COMMON_0` through `_31`
  - `regCOMPUTE_DISPATCH_INITIATOR`, `regCOMPUTE_DIM_X/Y/Z`, `regCOMPUTE_START_X/Y/Z`
  - `regCOMPUTE_PGM_LO/HI`, `regCOMPUTE_PGM_RSRC1/2/3`
  - `regCOMPUTE_USER_DATA_0` through `_15`
- Command processor and ring-buffer control under `xcd0_gc_cppdec`:
  - `regCP_RB*_BASE`, `regCP_RB*_CNTL`, `regCP_RB*_WPTR`, `regCP_RB*_RPTR_ADDR`
  - interrupt/status registers such as `regCP_INT_CNTL`, `regCP_INT_STATUS`, `regCP_FATAL_ERROR`
  - VMID, priority, doorbell, ECC, debug, and firmware program counter registers
- Doorbell/scheduler and MQD-related CP registers under `xcd0_gc_cppdec2`:
  - `regCP_RB_DOORBELL_CONTROL_SCH_0` through `_7`
  - `regCP_GFX_MQD_CONTROL`, `regCP_GFX_MQD_BASE_ADDR`, `regCP_RB_STATUS`
- SPI, HQD, TCP, GDS, RAS, and graphics context register blocks:
  - SPI arbitration/debug/resource reservation registers
  - HQD queue registers such as `regCP_HQD_ACTIVE`, `regCP_HQD_PQ_*`, `regCP_HQD_AQL_*`
  - TCP watchpoint and UTCL1-related registers
  - GDS VMID/resource/context-switch counters
  - RAS signature registers
  - Graphics pipeline state registers for DB, PA, CB, VGT, SPI, viewport/scissor, blend, depth/stencil, color target, streamout, and draw setup

Configuration pattern:

- Most early blocks use `_BASE_IDX 0`.
- The `xcd0_gc_gfxdec0` and `xcd0_gc_gfxudec` blocks use `_BASE_IDX 1`.
- Address-block comments provide hardware block grouping and base-address hints, for example:
  - `xcd0_gc_cppdec`, base address `0xc080`
  - `xcd0_gc_cppdec2`, base address `0xc600`
  - `xcd0_gc_spipdec`, base address `0xc700`
  - `xcd0_gc_gfxdec0`, base address `0x28000`
  - `xcd0_gc_gfxudec`, base address `0x30000`

Dependencies are implicit: this header depends on consumers knowing how to combine register offsets with base-index tables and how to access registers through AMDGPU register read/write helpers or packet-building code. No functions, structs, includes, or type definitions are visible in this chunk.

Integration role: this file is a hardware address map for the GC 9.4.3 ASIC generation. Driver code can refer to symbolic names like `regCP_HQD_PQ_CONTROL` instead of hard-coded offsets. The repeated aliases, such as `regCP_RB0_BASE` and `regCP_RB_BASE` sharing `0x1040`, preserve compatibility with different naming conventions for the same register.

Risks:

- These constants must exactly match the hardware specification; an incorrect offset can program the wrong GPU register.
- Aliased registers sharing offsets can be confusing during maintenance or automated analysis.
- Sequential register families are easy to update mechanically, but off-by-one errors would be hard to spot by review alone.
- Because this is a partial chunk, the include guards, generated-file metadata, surrounding register families, and any comments explaining generation provenance are not visible.

Study notes:

- Treat this as generated or spec-derived register metadata, not hand-written logic.
- Pay attention to `_BASE_IDX`; the same numeric offset can mean different physical addresses depending on the selected base block.
- The visible transition from compute/CP/SPI/HQD/TCP/GDS/RAS blocks into `gfxdec0` shows the file covers both command/compute infrastructure and graphics pipeline state.
- Register families often encode hardware multiplicity directly in the macro name: VMIDs `0..15`, color targets `0..7`, viewports `0..15`, queues/rings, and per-CU reservation controls.
