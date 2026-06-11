# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v1_7.c

Source group: `group-001337-24f816f90142`
Grouped report: `Docs/researches/groups/group-001337-24f816f90142_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v1_7.c`
Purpose: Data Fabric v1.7 support layer for DF initialization, broadcast-mode register access, channel-count queries, MGCG control, and one ECC-related control bit.

Important symbols/configuration:
- `df_v1_7_channel_number[]` maps encoded interleave/channel fields to real channel counts.
- `df_v1_7_sw_init()` clears `adev->df.hash_status`.
- `df_v1_7_enable_broadcast_mode()` toggles `FabricConfigAccessControl`.
- `df_v1_7_get_fb_channel_number()` reads `mmDF_CS_AON0_DramBaseAddress0`.
- `df_v1_7_update_medium_grain_clock_gating()` programs `mmDF_PIE_AON0_DfGlobalClkGater` using `DF_V1_7_MGCG_*`.
- `df_v1_7_enable_ecc_force_par_wr_rmw()` uses `WREG32_FIELD15`.

Dependencies:
- AMDGPU DF function table contract: `const struct amdgpu_df_funcs df_v1_7_funcs`.
- SOC15 register access macros and register definitions from the generated DF headers.

Integration role:
- Supplies the DF function table used by higher-level AMDGPU code for these ASICs.
- Encapsulates low-level DF register semantics behind generic `adev->df.funcs` callbacks.

Risks:
- Channel mapping table includes zeros for unsupported/unknown encodings; bad register values silently collapse to zero/one-channel behavior.
- Broadcast-mode helper resets control register to default on disable rather than restoring prior state.
- Hash-status support is only cleared here; no active query path exists in this revision.

Study notes:
- This file is small and table-driven; compare it against later DF revisions to see which features were added over time.
