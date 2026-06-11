# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr_smu_msg.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr_smu_msg.c`
- Purpose: DALSMC mailbox implementation for DCN3.2.x, including optional hard-min completion polling and MCLK/DMCUB coordination.
- Important symbols: `dcn32_smu_send_msg_with_param`, `dcn32_smu_set_hard_min_by_freq`, `dcn32_smu_send_fclk_pstate_message`, `dcn32_smu_send_cab_for_uclk_message`, `dcn32_smu_wait_for_dmub_ack_mclk`, `dcn32_smu_get_hard_min_status`, `dcn32_smu_wait_get_hard_min_status`.
- Dependencies: `dalsmc.h` message constants, register helper macros for `DAL_MSG/ARG/RESP`, tracing macros, ASIC-revision checks, `dcn32_smu13_driver_if.h` table IDs.
- Integration role: encapsulates the DCN3.2-specific PMFW command channel used by the main clock manager.
- Risks: success is defined as response register becoming `DALSMC_Result_OK`; there is no richer error decoding. Hard-min polling is version-gated and can spin/sleep up to 2 seconds. Several message IDs are duplicated locally because headers lag firmware.
- Study notes: the “hard min status” flow is the unique mechanism here; it explains why DCN3.2 clock updates can block until PMFW confirms fulfillment.
