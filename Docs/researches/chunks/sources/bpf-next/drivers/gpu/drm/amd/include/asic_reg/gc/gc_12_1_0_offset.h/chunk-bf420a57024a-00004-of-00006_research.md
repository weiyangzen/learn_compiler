## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 12.1.0. It contains only C preprocessor constants: each hardware register gets a `reg...` macro with a numeric offset/index and a paired `reg..._BASE_IDX` macro selecting base index `0` or `1`.

Visible address blocks cover many graphics pipeline units: `SQ/SQC/SQG`, `SPI`, `SX`, `TD/TA`, `DB/CB`, `RMI`, `UTCL1`, `TCP`, PA/SC rasterization state, shader program/user-data registers, color/depth render target state, VRS/HiZ/HiS, trap-screen/debug controls, and compute WGS dispatch registers. The chunk starts mid-definition and ends mid-definition, so this is only a partial view of the file.

Important symbols are register families rather than functions or types. Examples include `regSQ_CONFIG`, `regSQ_IND_INDEX`, `regSQ_IND_DATA`, shader setup registers such as `regSPI_SHADER_PGM_LO_PS`, `regSPI_SHADER_PGM_RSRC1_PS`, and repeated user-data ranges like `regSPI_SHADER_USER_DATA_PS_0` through `_31`. Graphics state blocks include viewport/scissor registers, `regCB_COLOR0_*` through `regCB_COLOR7_*`, depth/stencil registers like `regDB_Z_INFO`, and blend/raster controls such as `regCB_BLEND0_CONTROL`, `regPA_SU_SC_MODE_CNTL`, and `regPA_SC_AA_CONFIG`.

There are no includes, functions, structs, or build rules visible in this chunk. Its dependency is implicit: downstream AMDGPU driver code must include this header and use these macro names when programming MMIO/register packets. The paired `_BASE_IDX` values are ABI/tooling-relevant because register access helpers may combine the offset macro with the base-index macro; confusing `BASE_IDX 0` and `BASE_IDX 1` would target the wrong register aperture/base.

Integration role: this file is a hardware contract table for GC 12.1.0 register programming. It lets driver source use symbolic register names instead of hard-coded constants when configuring shader stages, render state, caches, debug/watchpoint/trap features, memory translation/cache controls, and compute dispatch state.

Risks: the values are dense, repetitive, and likely generated from hardware register specs, so manual edits are high risk. Off-by-one mistakes in repeated ranges such as viewport/scissor arrays, shader user-data slots, color target blocks, or `TCP_SET_HASH_MASK_*` registers could silently corrupt GPU programming. Another risk is using a register from a `BASE_IDX 1` block as if it belonged to a `BASE_IDX 0` block.

Study notes: treat this header as data, not logic. Read it by address block comments first, then by register prefix. `SPI` and `SQ` relate heavily to shader dispatch/programming/debug; `PA_SC`/`PA_CL`/`PA_SU` cover primitive assembly, clipping, scissor, viewport, raster, and sample state; `CB`/`DB` cover color/depth render targets; `TCP`/`UTCL1`/`RMI` expose cache/translation/interconnect controls.
