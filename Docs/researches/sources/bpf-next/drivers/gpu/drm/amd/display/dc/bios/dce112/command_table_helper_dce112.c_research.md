# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper_dce112.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper_dce112.c`
Legacy-parser DCE112 helper implementation. Functionally close to the helper2 variant, but it uses the legacy controller/encoder conversion helpers and fills the legacy helper-table symbol `dal_cmd_tbl_helper_dce112_get_table()`. The key study point is that DCE112 has both legacy and newer helper tables, with nearly duplicated logic but different entrypoints and minor type wiring.
