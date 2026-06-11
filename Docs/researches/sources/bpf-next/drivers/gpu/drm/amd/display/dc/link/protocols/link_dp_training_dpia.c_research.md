# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_dpia.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_dpia.c`
- Purpose: trains USB4 DPIA/DP tunneling links, including both DPCD traffic and USB4 `SET_CONFIG` message sequencing for transparent and non-transparent LTTPR modes.
- Key symbols/config: `dpia_configure_link()`, `core_link_send_set_config()`, `dpia_training_cr_*()`, `dpia_training_eq_*()`, `dpia_training_end()`, `dpia_training_abort()`, `dpia_perform_link_training()`. Local enums model USB4 message types/stages. `DPIA_CLK_SYNC_DELAY` and `DPIA_DEBUG_EXTENDED_AUX_RD_INTERVAL_US` shape wait behavior.
- Dependencies: combines classic DP helpers with DMUB/USB4 plumbing (`dm_helpers_dmub_set_config_sync`, `dc_process_dmub_dpia_set_tps_notification`, `link_dp_dpia.h`, `dc_dmub_srv.h`).
- Integration/risk/study notes: this file is effectively a protocol bridge between DP training semantics and tunneled USB4 control messages. It assumes the first hop (DPTX-to-DPIA) succeeds differently depending on LTTPR mode, and it must clean up both DPCD state and tunneling state on abort. Good study focus is the distinction between transparent mode (driver mostly writes DPCD) and non-transparent mode (driver actively coordinates each hop with `SET_CONFIG`).
