# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper.c`
Shared translation helpers from DAL enums/IDs into ATOMBIOS values for the legacy command path. Key functions are DCE-version helper-table selection (`dal_bios_parser_init_cmd_tbl_helper()`), controller/transmitter/encoder/clock-source conversion helpers, `dal_cmd_table_helper_assign_control_parameter()`, and `engine_bp_to_atom()`. This file is the normalization layer that lets command-table code stay revision-agnostic; risks are defaulting to debugger breaks or sentinel outputs on bad enums, and version tables exposing only the conversions a given ASIC path actually supports.
