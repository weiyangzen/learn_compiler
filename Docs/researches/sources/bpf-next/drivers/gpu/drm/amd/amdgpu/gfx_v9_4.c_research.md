# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4.c

Source group: `group-001344-106786513131`
Grouped report: `Docs/researches/groups/group-001344-106786513131_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4.c`
- Purpose: GFX9.4 RAS/EDC support for GC 9.4.1-class hardware, centered on reading, logging, and clearing hardware error counters.
- Important symbols/configuration:
  - `gfx_v9_4_edc_counter_regs[]`: table of per-block register locations plus `se_num` / `instance` iteration geometry.
  - `gfx_v9_4_ras_fields[]`: maps register bitfields to human-readable subblock names and SEC/DED extraction rules.
  - `gfx_v9_4_select_se_sh(...)`: programs `mmGRBM_GFX_INDEX` for SE/SH/instance targeting.
  - `gfx_v9_4_query_ras_error_count`, `gfx_v9_4_reset_ras_error_count`, `gfx_v9_4_query_ras_error_status`: exported RAS hooks.
  - `gfx_v9_4_ras_ops` and `gfx_v9_4_ras`: wiring into the amdgpu RAS framework.
- Dependencies:
  - Core amdgpu types and locks.
  - `soc15` register access macros and generated GC 9.4.1 offset/mask headers.
  - `amdgpu_ras` for feature gating and `ras_err_data`.
- Integration role:
  - Reads SRAM EDC counters under `adev->grbm_idx_mutex`.
  - Reads UTC/ATC-style ECC counters through indexed control registers.
  - Reports counts through `ras_err_data` and logs detailed subblock names with `dev_info`/`dev_warn`.
- Risks:
  - Very large static mapping tables must exactly match hardware documentation.
  - Query/reset logic relies on read-to-clear and selector side effects.
  - Visible probable copy/paste issue: both UTC query and reset paths program `mmATC_L2_CACHE_4K_DSM_INDEX` but then write `mmATC_L2_CACHE_2M_DSM_CNTL` instead of a 4K control register.
  - Uses a magic `0xe0000000` write to `mmGRBM_GFX_INDEX` in reset instead of the local selector helper.
- Study notes:
  - `soc15_reg_entry` is the iteration backbone; `se_num` and `instance` drive nested loops.
  - `soc15_ras_field_entry` is the name-to-bitfield dictionary that turns raw counters into structured logs.
