# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_10.c

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_10.c`
Purpose: UMC v8.10 RAS backend for swizzle-mode memory addressing, including error counting and normal-address-to-physical-address translation.

Important symbols/configuration: channel tables `umc_v8_10_channel_idx_tbl` and `_ext0`, `umc_v8_10_channelnum_map_colbit_table`, `get_umc_v8_10_reg_offset()`, `umc_v8_10_swizzle_mode_na_to_pa()`, and `umc_v8_10_convert_error_address()`. CE counting uses `MCUMC_STATUS`; poison mode is hardcoded true because control register access is unavailable.

Dependencies/integration: uses `amdgpu_ras`, `amdgpu_umc`, generated UMC headers, and generic channel iteration. The address mapping relies on macros from its header (`SWIZZLE_MODE_*`) plus total-channel calculations using `adev->gmc.num_umc` and `m_half_use`.

Integration role: version-specific backend for hardware where UE retirement depends on swizzle-mode mapping from normalized memory addresses to SoC physical addresses.

Risks: swizzle translation depends on matching total channel count to the lookup table in `umc_v8_10_get_col_bit()`. Unsupported channel counts return `U32_MAX` and fail conversion. CE counting differs between live and ECC-info paths: cached CE comes from `ce_count_lo_chip`, while live CE comes from MCA status only.

Study notes: read the header macros first, then the two-step conversion: clear/fill NA column bits, compute temporary address based on channel count/index, then rebuild physical address segments.
