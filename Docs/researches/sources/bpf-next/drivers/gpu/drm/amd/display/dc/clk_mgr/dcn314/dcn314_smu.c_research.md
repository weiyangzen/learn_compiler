# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.c`
- Purpose: SMU message transport layer for DCN3.14 PMFW-controlled clocks and tables.
- Important symbols: `dcn314_smu_send_msg_with_param`, `dcn314_smu_wait_for_response`, setters for dispclk/dppclk/dcfclk/deep-sleep dcfclk/dtbclk, watermark/DPM DRAM address programming, Z-state support, PME WA, and idle optimization.
- Dependencies: MP 13.0.5 register offsets, `REG_READ/WRITE`, kernel delay helpers, `dm_helpers_smu_timeout`, shared clock-manager debug flags, table IDs from `dcn314_smu.h`.
- Integration role: abstracts PMFW mailbox protocol so `dcn314_clk_mgr.c` can request clocks and transfer tables without open-coding register transactions.
- Risks: busy/timeout behavior is critical; failures are mostly surfaced as `-1`/asserts. `dcn314_smu_set_zstate_support` always sends `VBIOSSMC_MSG_AllowZstatesEntry` with different params, even for disallow, so semantics depend entirely on firmware behavior. Some message IDs are marked “TODO” or “not used”.
- Study notes: this file is mostly policy-free transport. The interesting behavior is error handling for failed hard-min DCFCLK and watermark table transfer.
