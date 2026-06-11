# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper2_dce112.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper2_dce112.c`
DCE112/DCN-capable helper table for the newer parser stack. It maps combo-PLL/DCN clock-source enums, V6 DIG/HPD encodings, display-clock types, and deep-color ratios for pixel clock v7 style payloads; the exported table is what `dal_bios_parser_init_cmd_tbl_helper2()` returns for DCE112 and many DCN versions. Main risk is that it still reuses some legacy generic helpers (`engine_bp_to_atom`, `phy_id_to_atom`, `clock_source_id_to_atom_phy_clk_src_id`) while leaving other slots `NULL`, so command support is intentionally narrow.
