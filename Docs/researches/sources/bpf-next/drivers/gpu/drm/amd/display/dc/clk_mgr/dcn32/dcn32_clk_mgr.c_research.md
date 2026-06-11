# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`
- Purpose: full-featured DCN3.2 clock manager with dynamic SMU DPM discovery, dentist programming, UCLK/FCLK policy, watermark upload, and extensive debug/logging support.
- Important symbols: `dcn32_init_clocks`, `dcn32_update_clocks`, `dcn32_update_clocks_update_dpp_dto`, `dcn32_update_clocks_update_dentist`, `dcn32_get_memclk_states_from_smu`, `dcn32_dump_clk_registers`, `dcn32_build_wm_range_table`, `dcn32_auto_dpm_test_log`. Static register tables vary for DCN3.20 vs 3.21.
- Dependencies: `dcn32_clk_mgr_smu_msg.*`, `dcn30` SMU helpers, `dcn31` DTB helpers, DML FPU watermark builder, DC resource-pool bounding-box update hook, DCCG/DMCU/stream encoder callbacks, ASIC revision helpers.
- Integration role: central policy layer for SMU-managed display, fabric, memory, and timing clocks. It discovers available DPM levels, clamps to HW/display-debug limits, drives hard min/max requests, updates DTOs and dentist dividers, and keeps DMCU/PMFW synchronized.
- Risks: very stateful ordering. Clock rounding to dentist divisors intentionally mutates requested clocks; transitions to/from divider `127` use FIFO pixel drop/add workarounds; many behaviors are gated by debug knobs and ASIC revision; update logic mixes PMFW hard mins with direct register programming when override mode is enabled.
- Study notes: this is the richest file in the set. Follow the lifecycle: `construct` allocates state, `init_clocks` queries DPM topology, `update_clocks` applies mode-specific requests, `get_memclk_states_from_smu` refreshes bounding boxes after SMU discovery.
