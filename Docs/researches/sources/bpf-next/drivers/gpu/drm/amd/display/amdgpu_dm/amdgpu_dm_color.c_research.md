# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_color.c

Source group: `group-001374-ada5817b1435`
Grouped report: `Docs/researches/groups/group-001374-ada5817b1435_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_color.c`
- Purpose: translates DRM color management state, AMD private color properties, and DRM `COLOR_PIPELINE` colorops into DC stream/plane programming: transfer functions, 1D LUTs, 3D LUTs, gamut-remap matrices, and HDR multiplier state.
- Important symbols: `amdgpu_dm_init_color_mod()`, `amdgpu_dm_verify_lut_sizes()`, `amdgpu_dm_verify_lut3d_size()`, `amdgpu_dm_check_crtc_color_mgmt()`, `amdgpu_dm_update_crtc_color_mgmt()`, and `amdgpu_dm_update_plane_color_mgmt()` are the main public entry points. Internal helpers do format conversion (`__drm_lut*_to_dc_gamma`, `__drm_ctm*_to_dc_matrix`), predefined TF mapping (`amdgpu_tf_to_dc_tf`, `amdgpu_colorop_tf_to_dc_tf`), and DC color-module parameter calculation.
- Dependencies: uses DRM colorop/property blob types, AMD DC types (`dc_transfer_func`, `dc_gamma`, `dc_3dlut`, `fixed31_32`), and the DC color module in `modules/color/color_gamma.h` via `mod_color_calculate_degamma_params()` and `mod_color_calculate_regamma_params()`.
- Integration role: called from atomic validation/update paths to fill `dc_stream_state` and `dc_plane_state`. It first tries the standardized colorop pipeline; if that parse/programming path fails, it falls back to AMD private plane properties. CRTC gamma/degamma/CTM are mapped onto available DC pre/post-blend blocks with explicit constraints.
- Risks: visible mutual exclusion exists for plane degamma vs CRTC degamma because hardware exposes only one useful pre-blend degamma path; commits enabling both are rejected. Legacy gamma handling is explicitly imperfect, especially when combined with atomic degamma. LUT sizes are strict (`4096`, legacy `256`, 3D LUT fixed to `17^3` entries, 12-bit), so userspace mismatches fail validation.
- Study notes: `hdr_mult` is S31.32 and assumes SDR white = 80 nits; PQ therefore maps normalized 1.0 to 80 nits. `BT2020_*` colorops are mapped to DC `TRANSFER_FUNCTION_BT709`, reflecting DC’s shared implementation rather than a separate enum. `__is_lut_linear()` treats linear ramps as bypass-equivalent, which affects whether blocks are programmed at all.
