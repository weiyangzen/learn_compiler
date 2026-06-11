# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_regamma_v.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_regamma_v.c`
- Purpose: manages underlay regamma LUT power, region/segment programming, and piecewise-linear LUT upload.
- Important symbols: `power_on_lut`, `set_bypass_input_gamma`, `configure_regamma_mode`, `regamma_config_regions_and_segments`, `program_pwl`, `dce110_opp_program_regamma_pwl_v`, `dce110_opp_power_on_regamma_lut_v`, `dce110_opp_set_regamma_mode_v`.
- Dependencies: DCE11 gamma/register headers, `dce110_transform_v.h`, `pwl_params`, `gamma_curve`, `pwl_result_data`.
- Integration role: exposes regamma hooks consumed by the underlay transform vtable.
- Risks: `configure_regamma_mode` computes `mode` but writes `0` to `mmGAMMA_CORR_CONTROL`, which looks suspicious; `dce110_opp_set_regamma_mode_v` is a stub; retry/poll loops are shallow.
- Study notes: upload sequence is region config -> bypass input gamma -> power LUT -> write PWL -> enable regamma -> return LUT power control to auto.
