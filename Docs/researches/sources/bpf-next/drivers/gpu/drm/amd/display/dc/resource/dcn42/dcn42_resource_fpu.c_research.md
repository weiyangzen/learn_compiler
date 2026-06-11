# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource_fpu.c

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource_fpu.c`
- Purpose: floating-point sideband logic for DCN4.2 resource code, currently limited to z-state support policy.
- Important symbols: `dcn42_decide_zstate_support()`.
- Dependencies: `dc`, `dc_state`, per-pipe `plane_state`, eDP/PSR/replay state on `dc_link`, and DML-produced bandwidth results in `context->bw_ctx.bw.dcn.clk`.
- Integration role: invoked from `dcn42_validate_bandwidth()` after DML2 validation when the caller requested programming-aware validation.
- Risks: logic explicitly handles only empty contexts and single-stream eDP specially; everything else falls back to `DCN_ZSTATE_SUPPORT_DISALLOW`. It assumes the single eDP stream has valid `sink`/`link` paths.
- Study notes: DCN4.2 explicitly disallows Z10 here; the only allowed low-power outcome is “Z8 only”.
