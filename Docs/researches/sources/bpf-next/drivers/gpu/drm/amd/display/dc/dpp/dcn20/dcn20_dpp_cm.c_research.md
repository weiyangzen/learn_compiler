# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp_cm.c

Source group: `group-001418-20494885642d`
Grouped report: `Docs/researches/groups/group-001418-20494885642d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp_cm.c`
- Purpose: DCN2 color-management implementation. It adds dual-bank gamut remap and input CSC, DCN2 degamma programming, blend gamma LUT programming, shaper LUT programming, 3D LUT programming, and HDR multiplier control.
- Important symbols: `dpp2_set_degamma_pwl`, `program_gamut_remap`, `dpp2_program_input_csc`, `dpp20_program_blnd_lut`, `dpp20_program_shaper`, `dpp20_program_3dlut`, `get3dlut_config`, `dpp20_set3dlut_ram10`, and `dpp20_set3dlut_ram12`.
- Dependencies: reuses DCN1 CM helpers from `dcn10_cm_common.h` and even DCN1 degamma helper routines (`dpp1_power_on_degamma_lut`, `dpp1_program_degamma_luta/b_settings`, `dpp1_degamma_ram_select`); register access comes through DCN2 tables/macros.
- Integration role: this is the main DCN2 CM backend used by `dcn20_dpp.c` and partly by `dcn201_dpp.c` through function-pointer reuse.
- Study notes: A/B bank switching is driven by debug-status reads rather than local software state; blend gamma and shaper follow the same “program inactive RAM, then switch mode” pattern; 3D LUT programming writes up to four sub-LUT selections using write-enable masks `0x1`, `0x2`, `0x4`, `0x8`.
- Risks: many state encodings are magic constants; `dpp20_set_3dlut_mode` ignores `is_color_channel_12bits` locally and relies on separate RW-control bits, which is non-obvious; shaper and 3D LUT flows do not show separate explicit memory-power handling in this file.
