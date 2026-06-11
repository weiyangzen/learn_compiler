# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_aux.c

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_aux.c`
- Purpose: software-driven DP AUX/I2C-over-AUX engine for DCE110-style hardware, including register arbitration, request framing, reply parsing, timeout programming, raw transfers, DMUB fallback, and retry policy.
- Important symbols/config: `acquire_engine`/`release_engine`, `submit_channel_request`, `read_channel_reply`, `get_channel_status`, `dce_aux_configure_timeout`, `dce_aux_transfer_raw`, `dce_aux_transfer_dmub_raw`, `dce_aux_transfer_with_retries`; uses `dal_ddc_open/close`, event logging, `dm_helper_dmub_aux_transfer_sync`, and AUX reply enums.
- Integration role / risks / study notes: sits between `ddc_service` and link training/DDC consumers; retry policy is nuanced (`AUX_ACKM`, AUX defer, timeout-as-defer after prior defer, DPIA special delay). Visible risks are heavy polling/udelay/fsleep behavior, payload mutation during ACKM handling, and logic split between direct DCE and DMUB paths that must stay behaviorally aligned.
