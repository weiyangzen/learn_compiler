# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/dcn30_fpu.h

Source group: `group-001403-29480b45140d`
Grouped report: `Docs/researches/groups/group-001403-29480b45140d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/dcn30_fpu.h`

Purpose: declaration surface for DCN3.0 FPU-side DML integration helpers.

Important symbols/configuration:
- Declares writeback population, MCIF arbitration programming, watermark/DLG calculation, SoC/clock bounding-box updates, optimal clock derivation, dummy latency search, watermark range table build, and BIOS-based SoC patching.
- Pulls in `core_types.h` and `dcn20/dcn20_optc.h`, exposing dependence on core DC state and timing-generator types.

Dependencies:
- Function signatures reference `struct dc`, `struct dc_state`, `struct resource_context`, `struct clk_mgr`, `struct clk_bw_params`, `struct dc_bounding_box_max_clk`, `display_e2e_pipe_params_st`, and `struct _vcs_dpi_soc_bounding_box_st`.

Integration role:
- Header used by the DCN3.0 display core to access the FPU-side DML support functions implemented in `dcn30_fpu.c`.

Risks:
- Interface mixes pure calculators with mutators of global/model state (`update_bw_bounding_box`, `patch_dcn30_soc_bounding_box`), so callers need to understand side effects.
- Naming is mostly DCN30-specific, but some helpers affect shared DML state and downstream DCN20-style DLG calculations.

Study notes:
- This header outlines the lifecycle: populate pipe inputs -> update SoC/bounding box -> build watermark tables -> calculate WM/DLG -> patch runtime-specific values.
