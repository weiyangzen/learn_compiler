# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn32/dcn32_hubp.c

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn32/dcn32_hubp.c`
Purpose: DCN3.2 HUBP specialization for MALL, SubVP, phantom pipes, cursor handling, and UCLK pstate forcing.

Important symbols/configuration: `hubp32_update_force_pstate_disallow` and `hubp32_update_force_cursor_pstate_disallow` program `UCLK_PSTATE_FORCE`; `hubp32_update_mall_sel` controls `USE_MALL_SEL`/`USE_MALL_FOR_CURSOR`; `hubp32_prepare_subvp_buffering` enables `FORCE_ONE_ROW_FOR_FRAME` and sets `CURSOR_REQ_MODE` for SubVP timing; `hubp32_phantom_hubp_post_enable` disables GSL, blanks HUBP, and waits for outstanding requests; `hubp32_cursor_set_attributes` computes cursor size, chooses MALL use when size exceeds 16 KiB, programs cursor registers, and caches state; `hubp32_init` enables “mission mode” via `HUBPREQ_DEBUG_DB` and clears `HUBP_TTU_DISABLE`.

Dependencies/integration: Reuses most DCN3.0/DCN3.1 behavior in `dcn32_hubp_funcs`, only overriding the new features. It integrates HUBP with newer memory/pstate management paths and cursor buffering policy.

Risks/study notes: Cursor attribute programming has hardware-sensitive calculations: width rounded to 64, color-format-dependent byte size, and MALL thresholding. `hubp32_init` exists but the vtable uses `hubp3_init`, so this function is visible yet not selected here; that looks worth checking in surrounding code.
