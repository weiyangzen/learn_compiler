# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn21/dcn21_dccg.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn21/dcn21_dccg.c`
- Purpose: DCN2.1 DCCG variant with different DPP DTO programming and S0i3-specific init handling.
- Important symbols/config: `dccg21_update_dpp_dto` programs `phase = ceil(req/10MHz)` and `modulo = trunc(ref/10MHz)`, enabling DTO even for unused pipes; `dccg21_init` skips `dccg2_init` when `dccg2_is_s0i3_golden_init_wa_done` detects the BIOS marker.
- Dependencies/integration/risk: depends on `dcn20_dccg.h` and `dcn21_dccg.h`; integration role is adapting clock programming to firmware and low-power resume behavior. Risk is heavy dependence on comments/hardware convention for the S0i3 marker value in `MICROSECOND_TIME_BASE_DIV`.
