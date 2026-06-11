# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.c`
- Purpose: DCN2.0 MPC implementation that extends DCN1.0 with richer blending controls, output denorm/clamp, output CSC, output gamma/OGAM programming, and stricter idle-state handling.
- Key symbols: `mpc2_update_blending()`, `mpc2_set_denorm()`, `mpc2_set_denorm_clamp()`, `mpc2_set_output_csc()`, `mpc2_set_ocsc_default()`, `mpc2_set_output_gamma()`, OGAM helpers (`mpc20_power_on_ogam_lut`, `mpc20_configure_ogam_lut`, `mpc20_program_ogam_pwl`), `dcn20_mpc_construct()`.
- Dependencies: reuses DCN1.0 tree-management helpers, adds color-management helpers from `dcn10_cm_common.h`, and depends on `dc->debug` / `work_arounds` for gamma workaround handling (`dedcn20_305_wa`).
- Integration/risk/study notes: this file is where MPC becomes color-pipeline aware. Double-buffered CSC/OGAM updates are frame-boundary sensitive; the code explicitly toggles coefficient banks and LUT RAM A/B. Good study focus is how generation layering works: topology stays mostly inherited from DCN1.0, while color and state semantics are upgraded here.
