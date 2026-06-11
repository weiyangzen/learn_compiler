# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c`
DCN2.01 clock manager for a simpler integrated path. It keeps the DCN2 dentist/DTO sequencing via `dcn20_update_clocks_update_dpp_dto()` and `dcn20_update_clocks_update_dentist()`, but `dcn201_update_clocks()` mostly updates cached clocks locally without the richer NV SMU voltage/pstate handshake used in `dcn20_clk_mgr.c`. Constructor logic reads `dprefclk` and VCO directly from `CLK4_*` registers, seeds max supported DPP/DISP values to 1.2 GHz, and optionally enables DFS bypass from BIOS capability flags; risk is fewer safeguards and more fixed assumptions.
