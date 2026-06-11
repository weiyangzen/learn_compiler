# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr_smu_msg.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr_smu_msg.h`
- Purpose: declarations and local constants for the DCN3.2 SMU-message helper layer.
- Important symbols: `FCLK_PSTATE_NOTSUPPORTED`, `FCLK_PSTATE_SUPPORTED`, prototypes for FCLK/UCLK/WM/PME/mclk-ack helpers, `dcn32_smu_set_hard_min_by_freq`.
- Dependencies: `core_types.h`, `dcn30/dcn30_clk_mgr_smu_msg.h`.
- Integration role: bridge header between `dcn32_clk_mgr.c` and `dcn32_clk_mgr_smu_msg.c`.
- Risks: contains local duplicates of message/result constants “until available in dalsmc”, so drift between headers is possible.
- Study notes: small but important because it documents which PMFW actions DCN3.2 adds beyond the reused DCN3.0 mailbox layer.
