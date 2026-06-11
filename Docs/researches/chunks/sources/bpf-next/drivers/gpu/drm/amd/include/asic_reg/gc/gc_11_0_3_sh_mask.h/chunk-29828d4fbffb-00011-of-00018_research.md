## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a hardware register bitfield mask header for AMD GC 11.0.3 GPU blocks. It defines preprocessor constants only: each visible register field gets a `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro. The file is likely consumed by AMDGPU DRM code that programs or decodes GPU MMIO/register packet values.

Important visible register areas include primitive/raster setup (`PA_SU_*`, `PA_SC_*`), tessellation and geometry front-end control (`VGT_*`, `GE_NGG_SUBGRP_CNTL`), depth/stencil state (`DB_*`), color buffer render target state (`CB_COLOR0` through `CB_COLOR7`), command processor controls (`CP_MEC_CNTL`, `CP_ME_CNTL`), GRBM selection (`GRBM_GFX_CNTL`), PA enhancement/debug/perf registers, and SQ shader/debug memory registers.

The macro naming is highly regular and ABI-relevant: code can construct a register value by shifting a field into its `__SHIFT` position and masking with the corresponding `__MASK`. Examples include `VGT_SHADER_STAGES_EN__PRIMGEN_EN_MASK`, `PA_SC_AA_CONFIG__MSAA_NUM_SAMPLES_MASK`, `CB_COLOR0_INFO__FORMAT_MASK`, `CP_ME_CNTL__ME_HALT_MASK`, and `SH_MEM_CONFIG__ICACHE_USE_GL1_MASK`. Many masks span full 32-bit registers, such as `*_MASK 0xFFFFFFFFL`, while others define packed subfields.

The chunk is organized partly by hardware address blocks. Visible block labels include `gc_pfvf_cpdec`, `gc_pfvf_grbmdec`, `gc_pfvf_padec`, and `gc_pfvf_sqdec`. These group command processor, graphics register bus manager, primitive/raster backend, and shader queue related register definitions.

There are repeated render-target layouts for `CB_COLOR0` through `CB_COLOR7`: base address, view, info, attributes, FDCC/DCC control, DCC base, base extension, DCC base extension, and attribute extension registers. This repetition is important for driver code that iterates color attachments while applying per-target register offsets elsewhere.

Dependencies are minimal in this visible chunk: it is pure C preprocessor data with no functions, structs, includes, or local helper macros shown. It depends semantically on companion register address headers and driver code that knows when each field is valid, but those are not visible here.

Risks are mostly register-definition risks: one wrong shift or mask silently programs the wrong hardware bits. Reserved fields such as `DB_HTILE_SURFACE__RESERVED_FIELD_*`, `PA_SC_BINNER_EVENT_CNTL_*__RESERVED_*`, and `PA_SC_ENHANCE_*__ECO_SPARE*` should be treated cautiously unless caller code has hardware guidance. The chunk begins and ends mid-file, with an incomplete first visible line and a truncated `SQ_SHADER_TBA_HI__ADDR_HI_MASK`, so this view is not sufficient to validate file guards, includes, generation metadata, or the complete SQ register definitions.

Study notes: read this as a generated hardware contract rather than hand-authored logic. The key skill is mapping a macro family to a GPU block and understanding packed register composition. For compiler or binary tooling work, these constants are useful for decoding command streams, register dumps, and driver writes into named fields, especially around shader stages, NGG, VRS, MSAA, render-target metadata compression, and CP halt/reset controls.
