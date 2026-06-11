# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_smu.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_smu.c`
- Purpose: DCN3.16 PMFW mailbox transport and clock/table control.
- Important symbols: `dcn316_smu_send_msg_with_param`, `dcn316_smu_wait_for_response`, setters for disp/dpp/dcf/dtb/idle optimization, table transfers, `dcn316_smu_get_dpref_clk`, `dcn316_smu_get_smu_fclk`.
- Dependencies: MP 13.0.8 offsets and masks, shared helper macros, timeout reporting, delay helpers.
- Integration role: low-level PMFW interface used by `dcn316_clk_mgr.c`.
- Risks: unlike 3.14, failed non-timeout responses are not specially classified; response value handling is mostly “wait, send, assert on busy timeout”. Some defined messages like `SetPhyclkVoltageByFreq` are not wrapped by visible helpers.
- Study notes: compare directly with 3.14 SMU transport; the message map is similar but PMFW register block changed.
