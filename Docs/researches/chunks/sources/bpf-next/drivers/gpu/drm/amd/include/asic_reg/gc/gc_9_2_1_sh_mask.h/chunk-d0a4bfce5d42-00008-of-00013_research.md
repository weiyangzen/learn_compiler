## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask/shift header for the GC 9.2.1 graphics block. It contains only C preprocessor constants: no functions, types, includes, or executable logic are visible. The definitions describe hardware register field positions (`__SHIFT`) and bit masks (`_MASK`) used by driver code to compose or decode 32-bit MMIO/packet register values.

Important visible symbol groups include shader/pixel input controls (`SPI_PS_INPUT_CNTL_19` through `_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`), shader export formats (`SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, `SPI_SHADER_COL_FORMAT`), blend/color-buffer controls (`SX_*`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_COLOR0_*` through partial `CB_COLOR2_*`), depth/stencil controls (`DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_ALPHA_TO_MASK`, `DB_HTILE_SURFACE`), primitive/rasterization state (`PA_CL_*`, `PA_SU_*`, `PA_SC_*`), draw and vertex geometry controls (`VGT_*`, `IA_ENHANCE`, `WD_ENHANCE`), and streamout/tessellation/geometry shader state (`VGT_STRMOUT_*`, `VGT_TESS_*`, `VGT_GS_*`, `VGT_SHADER_STAGES_EN`).

The constants follow a consistent ABI-facing naming scheme: `REGISTER__FIELD__SHIFT` gives the low bit, and `REGISTER__FIELD_MASK` gives the field mask. Many repeated register families share identical layouts, for example `CB_BLENDn_CONTROL`, `SX_MRTn_BLEND_OPT`, `CB_COLORn_INFO`, and `PA_SC_AA_SAMPLE_LOCS_*`. These are likely consumed by AMD DRM register programming code and must match hardware packet/register specifications exactly.

Dependencies are implicit rather than lexical: code using this header depends on these macro names and exact numeric values. The `L` suffix on masks makes them long integer constants; consumers should still be careful when combining high-bit masks such as `0x80000000L`, especially across 32-bit and 64-bit compilation assumptions.

Integration role: this file is a low-level register schema for the AMDGPU driver. It provides the bit layout layer used by higher-level state setup code for shaders, rasterization, blending, depth/stencil, streamout, tessellation, and render-target surface configuration. It is ABI/binary-tooling relevant because wrong shifts or masks directly produce invalid command streams or incorrect GPU state.

Risks and study notes:
- The chunk begins mid-token (`HIFT 0x0`), so the first visible line is incomplete and should not be interpreted as a valid definition.
- Some field names intentionally contain repeated `MASK`, such as `VGT_STRMOUT_CONFIG__RAST_STREAM_MASK_MASK`; this appears to encode a field named `RAST_STREAM_MASK`, not a typo visible from context.
- Reserved fields are exposed in `VGT_GS_MODE`; callers should avoid setting reserved bits unless surrounding code/specs require it.
- Repeated MRT/color-target families are easy to copy incorrectly; compare register index and field prefix when editing.
- Full-width masks like `0xFFFFFFFFL` represent entire 32-bit payload registers, addresses, or packed float/control words.
