# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn42/dcn42_dpp.c

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn42/dcn42_dpp.c`
- Purpose: DCN4.2 DPP specialization that adds CM histogram support and adapts format setup for split alpha LUT registers.
- Important symbols: `get_hist_rgb_luma_coefs`, `dpp42_dpp_cm_hist_control`, `dpp42_dpp_cm_hist_read`, `dpp42_dpp_setup`, `dcn42_dpp_funcs`, `dpp42_construct`.
- Dependencies: reuses DCN401 read-state/cursor/scaler helpers, DCN35 clock/bias helper, and DCN3 CM helpers for gamma/post-CSC.
- Integration role: extends the DCN401-style DPP with histogram control/read callbacks in the vtable.
- Risks: histogram read accumulates into `hist_out` rather than replacing contents; readiness collapses buffer A/B with a boolean OR, so the active source buffer is not distinguished; setup logic remains largely copy-pasted from DCN401.
- Study notes: histogram RGB-to-Y conversion uses hardcoded s6.12 coefficients for BT.709 vs BT.2020, selected only from color-space enums.
