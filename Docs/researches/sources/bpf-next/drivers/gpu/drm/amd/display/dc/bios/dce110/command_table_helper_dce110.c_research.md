# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce110/command_table_helper_dce110.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce110/command_table_helper_dce110.c`
DCE110-specific helper-table implementation for legacy command tables. Compared with DCE60/80, it changes DIG mode/HPD mappings, treats DIG FE selection as manually programmed (`dig_encoder_sel_to_atom()` always `0`), and supports newer clock-source encodings like DFS/DP DTO/VCE. Its function table deliberately leaves several generic legacy callbacks `NULL` (`assign_control_parameter`, `transmitter_bp_to_atom`, `clock_source_id_to_ref_clk_src`), so the surrounding command-table revision logic must avoid older command payloads on this path.
