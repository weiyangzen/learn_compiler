# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn201/dcn201_dpp.c

Source group: `group-001418-20494885642d`
Grouped report: `Docs/researches/groups/group-001418-20494885642d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn201/dcn201_dpp.c`
- Purpose: DCN2.01 specialization layer. It reuses most DCN2/DCN1 logic but overrides CNV setup, tap-selection heuristics, and construction-time capability limits.
- Important symbols: `dpp201_cnv_setup`, `dpp201_get_optimal_number_of_taps`, `IDENTITY_RATIO`, `dcn201_dpp_funcs`, `dcn201_dpp_cap`, and `dpp201_construct`.
- Dependencies: reuses `dpp20_read_state`, `dpp2_set_degamma`, `dpp2_set_degamma_pwl`, `dpp20_program_blnd_lut`, `dpp20_program_shaper`, `dpp20_program_3dlut`, `dpp2_cnv_set_alpha_keyer`, `dscl2_calc_lb_num_partitions`, plus DCN1 scaler/full-bypass helpers.
- Integration role: this file is effectively a policy shim over the DCN2 implementation, selecting which older/newer helpers match DCN201 hardware.
- Visible behavioral differences: `dpp201_cnv_setup` uses `dpp1_program_input_csc` instead of the DCN2 A/B-bank CSC path; the tap heuristic clamps exact 8.0 ratios down by one LSB, rounds unsupported odd chroma horizontal taps down to even, and collapses identity ratios to 1-tap unless `always_scale` is set.
- Risks: input CSC adjustment data is ignored in `dpp201_cnv_setup` even though the DCN20 path can use caller-provided matrices; the FP16-scaling rejection only triggers when both width and height differ; the function table mixes DCN1 gamut-remap setter with DCN2 gamut-remap getter, which is a notable asymmetry.
