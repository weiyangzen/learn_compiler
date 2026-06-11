# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn32/dcn32_hubbub.c

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn32/dcn32_hubbub.c`
- Purpose: DCN3.2 HUBBUB specialization. It keeps the DCN31 CRB model but adds request-rate limiting, USR retraining watermarks, separate UCLK/FCLK pstate watermarks, MALL state query, and ASIC-specific stutter/SDP handling.
- Important symbols/configuration: `DCN32_CRB_SEGMENT_SIZE_KB = 64`; `hubbub32_set_request_limit()` derives `SDPIF_REQUEST_RATE_LIMIT`; `hubbub32_program_usr_watermarks()` and `hubbub32_force_usr_retraining_allow()` expose new retraining controls; `hubbub32_program_pstate_watermarks()` splits UCLK and FCLK watermark registers; `hubbub32_init_watermarks()` clones set A into B/C/D; `hubbub32_wm_read_state()` reads back urgency, SR, UCLK, FCLK, and USR banks; `hubbub32_get_mall_en()` reports MALL usage from arbiter bits.
- Dependencies: reuses many DCN30/DCN31 helpers (`hubbub3_*`, `hubbub2_*`, `hubbub1_*`) and consults ASIC revision helpers from `dal_asic_id.h`.
- Integration role: serves as the base for later DCN35/401/42 work by formalizing modern watermark families and SDPIF coordination during watermark transitions.
- Risks/study notes: `disable_stutter_for_wm_program` introduces a sequencing dependency: some ASICs require temporarily giving SDP control to DF and disabling self-refresh before raising watermarks. `convert_and_clamp()` silently clamps instead of asserting, unlike DCN31, which changes failure visibility.
