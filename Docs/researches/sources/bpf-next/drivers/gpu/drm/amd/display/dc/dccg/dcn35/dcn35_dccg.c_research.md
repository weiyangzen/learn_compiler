# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn35/dcn35_dccg.c

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn35/dcn35_dccg.c`
- Purpose: large DCN3.5 DCCG implementation with two styles of control: the active legacy-style `dccg35_funcs` and an unused “new” callback set `dccg35_funcs_new` centered on explicit root-clock-gating choreography.
- Important symbols: `dccg35_update_dpp_dto()` and `dccg35_dpp_root_clock_control()` manage DPP clocks plus root gating; `dccg35_set_dtbclk_dto()` adds debug logging and keeps `PIPE_DTO_SRC_SEL` programming out of DTO updates; `dccg35_enable/disable_symclk_se()` add FE/BE symclk topology management for MST-style sharing; `dccg35_enable/disable_dscclk()` switch between DTO-driven and refclock DSC; many `*_rcg` helpers program root-gate-disable bits.
- Dependencies: builds on DCN3.1 helpers for several existing paths, uses `resource.h` and `logger_types.h` for broader display integration, and still reuses DCN2 common helper callbacks.
- Integration role: this is the first visible generation where DCCG is also managing FE/BE symclk topology, richer root-gating policy, and more extensive debug logging. It exports both old and new control patterns, though only the old table is installed by `dccg35_create()`.
- Risks: `dccg35_funcs_new` is effectively dead code in this file; `dccg35_is_symclk32_se_src_functional_le_new()` ignores its `symclk_32_se_inst` argument and always reads `SYMCLK32_SE3_*`; `dccg35_disable_symclk32_se()` comments out root-gate-disable writes; `dccg35_set_dtbclk_dto()` only disables when both `ref_dtbclk_khz` and requested rate are zero, leaving mixed-zero cases untreated.
- Study notes: split the file mentally into three layers: legacy public callbacks, experimental “new” callbacks, and low-level root-gating/source-select helpers. The `(void)&...` lines in `dccg35_create()` exist only to silence unused-function warnings.
