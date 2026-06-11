# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_smu.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_smu.c`
- Purpose: PMFW mailbox implementation for DCN3.15, including indexed-register write retry for message ID delivery.
- Important symbols: `dcn315_smu_send_msg_with_param`, `dcn315_smu_wait_for_response`, `SMU_REGISTER_WRITE_RETRY_COUNT`, getters for DPREF/DTB clocks, setters for disp/dpp/dcf/dtb/idle optimization, table transfer helpers.
- Dependencies: MP 13.0.5 offsets, indexed register access macros `IX_REG_SET_SYNC`/`IX_REG_GET_SYNC`, shared debug flags, helper timeout reporting.
- Integration role: concrete transport for all SMU operations used by `dcn315_clk_mgr.c`.
- Risks: message-ID writes can fail and are retried only five times; unlike 3.14, there is less explicit handling of non-OK firmware results beyond timeout/assert paths. `dcn315_smu_get_dtbclk` exists but is unused in the visible clock-manager code.
- Study notes: the register programming sequence differs materially from 3.14/3.16; that is the main platform-specific detail here.
