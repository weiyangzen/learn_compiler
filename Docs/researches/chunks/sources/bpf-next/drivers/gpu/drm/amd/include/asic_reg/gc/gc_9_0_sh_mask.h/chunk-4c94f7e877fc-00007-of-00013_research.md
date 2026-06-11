## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU GFX9 register bitfield header. It defines preprocessor constants for register field shifts and masks, not executable logic. The visible region covers graphics pipeline state for color buffer output, scissor/viewport state, raster configuration, shader interpolation inputs, blend/depth/stencil control, primitive setup, clipping, point/line state, and early tessellation/output path fields.

Important symbol pattern: every register field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These constants are intended for composing or decoding 32-bit MMIO/register packet values. Many masks use full-register `0xFFFFFFFFL` for float/data payload registers, while packed control registers expose narrow bit ranges.

Key visible register groups:

- `CB_SHADER_MASK`, `SPI_SHADER_COL_FORMAT`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, `CB_BLEND[0-7]_CONTROL`, `CB_COLOR_CONTROL`: color export, MRT format/downconvert, blend optimization, and blend enable/function controls.
- `PA_SC_GENERIC_SCISSOR_*`, `PA_SC_VPORT_SCISSOR_[0-15]_*`, `PA_SC_VPORT_ZMIN/ZMAX_[0-15]`, `PA_CL_VPORT_*_[0-15]`: viewport/scissor and viewport transform/depth range state for up to 16 viewports.
- `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_TILE_STEERING_OVERRIDE`, `PA_SC_SCREEN_EXTENT_CONTROL`: raster backend/tile steering and shader-engine mapping fields.
- `SPI_PS_INPUT_CNTL_[0-31]`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_PS_IN_CONTROL`, `SPI_INTERP_CONTROL_0`, `SPI_BARYC_CNTL`: pixel shader input interpolation, barycentric, default attribute, sprite texture, and FP16 interpolation controls. Entries `0-19` include `CYL_WRAP` and `PT_SPRITE_TEX`; entries `20-31` visibly omit those fields.
- `DB_DEPTH_CONTROL`, `DB_STENCIL_CONTROL`, `DB_STENCILREFMASK`, `DB_STENCILREFMASK_BF`, `DB_EQAA`, `DB_SHADER_CONTROL`: depth/stencil test, EQAA/sample behavior, shader depth/stencil export, mask export, and ordered pixel shader related state.
- `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, `PA_CL_UCP_*`: clip-plane enable/control, viewport transform enable, vertex shader output sideband selection, and NaN/Inf handling.
- `PA_SU_SC_MODE_CNTL`, `PA_SU_LINE_STIPPLE_*`, `PA_SU_PRIM_FILTER_CNTL`, `PA_SU_SMALL_PRIM_FILTER_CNTL`, `PA_SU_POINT_*`, `PA_SU_LINE_CNTL`, `PA_SU_OVER_RASTERIZATION_CNTL`: primitive setup, culling, polygon mode, line stipple, point/line sizing, small primitive filtering, and over-rasterization.
- `VGT_*` registers such as `VGT_DRAW_INITIATOR`, `VGT_DMA_BASE`, `VGT_MULTI_PRIM_IB_RESET_INDX`, `VGT_OUTPUT_PATH_CNTL`, `VGT_HOS_*`: draw initiation, DMA base address fields, primitive restart, output path, and tessellation-related controls.
- `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, `CP_VMID`: command processor context identity/performance monitor fields.

Dependencies are implicit: users must include the matching register-offset/address header for the same GC/GFX9 block, plus driver helper macros or write paths that apply `SHIFT`/`MASK` values. This header alone does not define register addresses, enums for field values, or helper functions.

Integration role is ABI/hardware-facing: these constants encode the bit layout expected by AMD GFX9 hardware. Kernel driver code, packet builders, debug dumps, and register programming paths can use them to set exact fields without hard-coded literals. Because the names are hardware-register names, they also act as a stable bridge between vendor register specifications and C code.

Risks are mostly correctness and maintenance risks. Any wrong shift/mask silently programs the wrong hardware bits. Repeated generated blocks make manual edits error-prone, especially numbered series like viewport/scissor registers and `SPI_PS_INPUT_CNTL_[0-31]`. The chunk is a partial file view and starts mid-context, so include guards, generation comments, neighboring register definitions, and any local conventions are not visible here.

Study notes: read these macros as a register map rather than normal C logic. For a field value, the usual operation is to mask/shift into a 32-bit register word; for decoding, mask then shift down. Pay attention to repeated per-MRT, per-viewport, and per-input patterns, and to visible exceptions such as `SPI_PS_INPUT_CNTL_20+` having fewer fields than `0-19`.
