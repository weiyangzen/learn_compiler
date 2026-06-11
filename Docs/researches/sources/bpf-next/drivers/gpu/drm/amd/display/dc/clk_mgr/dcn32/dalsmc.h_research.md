# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dalsmc.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dalsmc.h`
- Purpose: shared DAL-to-SMU message ID and result-code definitions for DCN3.2.x.
- Important symbols: `DALSMC_MSG_*` values, `DALSMC_Result_*`, `CHECK_HARD_MIN_CLK_*` bitmasks, `FclkSwitchAllow_e`.
- Dependencies: none beyond basic C preprocessor usage.
- Integration role: forms the message ABI consumed by `dcn32_clk_mgr_smu_msg.c`.
- Risks: these constants are firmware ABI; mismatches would break every SMU mailbox request silently or catastrophically.
- Study notes: `DALSMC_MSG_ReturnHardMinStatus` and the hard-min bitmasks are especially important for the DCN3.2 hard-min polling logic.
