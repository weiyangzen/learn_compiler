# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_clk_mgr.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_clk_mgr.h`
- Purpose: type declarations and lifecycle entry points for the DCN3.15 clock manager.
- Important symbols: `struct clk_mgr_dcn315`, `struct dcn315_smu_watermark_set`, `dcn315_clk_mgr_construct`, `dcn315_clk_mgr_destroy`.
- Dependencies: `clk_mgr_internal.h`, forward declaration of `struct dcn315_watermarks`.
- Integration role: wraps the generic manager with SMU watermark storage.
- Risks: no logic, but this header shows that 3.15 keeps fewer exported helpers than 3.14.
- Study notes: useful for comparing family-specific wrapper shape across 314/315/316.
